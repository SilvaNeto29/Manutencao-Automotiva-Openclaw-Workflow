# Veículos Workflow

**Versão:** 5.0  
**Objetivo:** Registrar e consultar abastecimentos, manutenções, lavagens e impostos de veículos via mensagem de texto ou áudio no Telegram.

---

## Configuração

### Variáveis de ambiente

Crie um arquivo `.env` na raiz do workspace com as seguintes variáveis:

```env
GROQ_API_KEY=sua_chave_aqui
WORKSPACE_PATH=/caminho/para/seu/workspace
DB_PATH=/caminho/para/seu/workspace/veiculos.db
```

Nunca escreva os valores dessas variáveis em nenhuma mensagem ou log. Sempre leia do ambiente com `source $WORKSPACE_PATH/.env`.

### Banco de dados

Crie o banco SQLite rodando no terminal:

```bash
sqlite3 $DB_PATH
```

Cole os schemas abaixo e saia com `.quit`:

```sql
CREATE TABLE abastecimentos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    data TEXT,
    veiculo TEXT,
    odometro REAL,
    litros REAL,
    valor_total REAL,
    tipo_combustivel TEXT,
    posto TEXT,
    bandeira TEXT,
    pagamento TEXT,
    observacoes TEXT,
    criado_em TEXT DEFAULT (datetime('now', 'localtime'))
);

CREATE TABLE manutencoes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    data TEXT,
    veiculo TEXT,
    categoria TEXT,
    tipo TEXT,
    descricao TEXT,
    valor_pecas REAL,
    valor_mao_de_obra REAL,
    valor_total REAL,
    odometro REAL,
    local TEXT,
    proxima_km REAL,
    proxima_data TEXT,
    pagamento TEXT,
    observacoes TEXT,
    criado_em TEXT DEFAULT (datetime('now', 'localtime'))
);

CREATE TABLE lavagens (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    data TEXT,
    veiculo TEXT,
    tipo TEXT,
    valor REAL,
    local TEXT,
    pagamento TEXT,
    observacoes TEXT,
    criado_em TEXT DEFAULT (datetime('now', 'localtime'))
);

CREATE TABLE impostos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    data TEXT,
    veiculo TEXT,
    categoria TEXT,
    descricao TEXT,
    valor REAL,
    vencimento TEXT,
    pago INTEGER DEFAULT 0,
    pagamento TEXT,
    observacoes TEXT,
    criado_em TEXT DEFAULT (datetime('now', 'localtime'))
);
```

Campos calculados para abastecimentos — usar nas consultas, nunca gravar:

```sql
ROUND(valor_total / litros, 2) AS valor_litro
ROUND(odometro / litros, 2) AS km_l
```

Campos calculados para manutenções — usar nas consultas, nunca gravar:

```sql
COALESCE(valor_total, valor_pecas + valor_mao_de_obra) AS custo_total
```

### Veículos

Edite a tabela abaixo com os seus veículos antes de usar. O sistema normaliza apelidos para o nome canônico na hora de salvar.

| O usuário diz                     | Salvar como       |
| --------------------------------- | ----------------- |
| "carro", "[apelido do seu carro]" | `[Nome do carro]` |
| "moto", "[apelido da sua moto]"   | `[Nome da moto]`  |

Se o veículo não se encaixar em nenhuma entrada da tabela, salvar como falado.

---

## Gatilho — Detectar intenção

Analisar a mensagem recebida (texto ou áudio transcrito) e identificar a intenção:

| Intenção                    | Palavras-chave                                                                         | Fluxo                    |
| --------------------------- | -------------------------------------------------------------------------------------- | ------------------------ |
| **Registrar abastecimento** | "abasteci", "coloquei gasolina", "botei combustível", "litros", "posto"                | REGISTRO → ABASTECIMENTO |
| **Registrar manutenção**    | "troquei", "consertei", "revisão", "mecânico", "oficina", "peça", "mão de obra"        | REGISTRO → MANUTENÇÃO    |
| **Registrar lavagem**       | "lavei", "lavagem", "limpeza", "polimento", "cera"                                     | REGISTRO → LAVAGEM       |
| **Registrar imposto**       | "IPVA", "licenciamento", "multa", "seguro", "vistoria", "transferência", "despachante" | REGISTRO → IMPOSTO       |
| **Consultar**               | "quanto gastei", "último", "média", "histórico", "total", "quando foi"                 | CONSULTA                 |

Em caso de ambiguidade, perguntar ao usuário qual intenção antes de prosseguir.

---

## FLUXO DE ÁUDIO (todas as intenções de registro)

### Passo 1 — Detectar tipo de entrada

**Se for ÁUDIO:** executar Passo 2, depois identificar a intenção e seguir o fluxo correto.  
**Se for TEXTO:** identificar a intenção e seguir direto para o fluxo correto.

### Passo 2 — Transcrever áudio

#### 2.1 Baixar o arquivo de áudio do Telegram

```bash
curl -L "TELEGRAM_FILE_URL" -o /tmp/audio_veiculo.ogg
```

#### 2.2 Transcrever com Groq API

```bash
source $WORKSPACE_PATH/.env && \
curl -X POST https://api.groq.com/openai/v1/audio/transcriptions \
  -H "Authorization: Bearer $GROQ_API_KEY" \
  -F "file=@/tmp/audio_veiculo.ogg" \
  -F "model=whisper-large-v3-turbo" \
  -F "language=pt" \
  -F "response_format=text"
```

#### 2.3 Limpar arquivo temporário

```bash
rm /tmp/audio_veiculo.ogg
```

---

## REGISTRO — ABASTECIMENTO

### Extração de campos

**Valores permitidos — tipo_combustivel:**

- `Gasolina Comum`
- `Gasolina Aditivada`
- `Etanol`
- `Diesel`
- `GNV`

> "gasolina" → `Gasolina Comum` | "aditivada" → `Gasolina Aditivada` | "álcool" → `Etanol`  
> Se não especificado, assumir `Gasolina Comum`.

**Valores permitidos — pagamento:**

- `Pix` | `Débito` | `Crédito` | `Dinheiro` | `Vale Combustível`

> "cartão" sem especificação → `null`

**Regras para Posto e Bandeira:**

| O usuário diz       | Posto                | Bandeira       |
| ------------------- | -------------------- | -------------- |
| "Shell [local]"     | `Shell - [local]`    | `Shell`        |
| "Ipiranga [local]"  | `Ipiranga - [local]` | `Ipiranga`     |
| "BR" ou "Petrobras" | nome como falado     | `BR Petrobras` |
| "Raízen"            | nome como falado     | `Shell`        |
| "Ale"               | nome como falado     | `Ale`          |
| "Vibra"             | nome como falado     | `Vibra`        |

Localização faz parte do nome do Posto, não da Bandeira. Se a bandeira não for identificável, deixar `null`.

**Regras gerais:**

- Campos não mencionados ficam `null`. Nunca inventar valores.
- Valores monetários: só o número (`"R$ 192,50"` → `192.50`)
- Data: se não mencionada, usar hoje em `YYYY-MM-DD`

**JSON esperado:**

```json
{
  "data": "YYYY-MM-DD",
  "veiculo": "nome canônico ou null",
  "odometro": "número ou null",
  "litros": "número ou null",
  "valor_total": "número ou null",
  "tipo_combustivel": "valor da lista",
  "posto": "texto ou null",
  "bandeira": "texto ou null",
  "pagamento": "valor da lista ou null",
  "observacoes": "texto ou null"
}
```

### Gravação

```bash
source $WORKSPACE_PATH/.env && \
sqlite3 $DB_PATH \
  "INSERT INTO abastecimentos (data, veiculo, odometro, litros, valor_total, tipo_combustivel, posto, bandeira, pagamento, observacoes)
   VALUES ('DATA', 'VEICULO', ODOMETRO, LITROS, VALOR_TOTAL, 'TIPO_COMBUSTIVEL', 'POSTO', 'BANDEIRA', 'PAGAMENTO', 'OBSERVACOES');"
```

Campos `null` devem ser inseridos como `NULL` sem aspas.

### Confirmação no Telegram

```
✅ Abastecimento registrado!
Veículo: [valor ou "não informado"]
Litros: [valor ou "não informado"]
Valor: R$ [valor ou "não informado"]
Posto: [valor ou "não informado"]
Data: [valor]
```

---

## REGISTRO — MANUTENÇÃO

### Extração de campos

**Valores permitidos — categoria (tipo do serviço):**

- `Preventiva` — revisão programada, troca de óleo por km
- `Corretiva` — conserto de algo que quebrou
- `Recall` — convocação do fabricante
- `Estética` — polimento, película, personalização

**Valores permitidos — tipo (sistema do veículo):**

- `Mecânica` | `Elétrica` | `Pneus` | `Freios` | `Suspensão` | `Revisão` | `Outros`

> Exemplos: "troquei pneu" → tipo `Pneus`, categoria `Corretiva` | "revisão dos 10 mil" → tipo `Revisão`, categoria `Preventiva`

**Valores permitidos — pagamento:**

- `Pix` | `Débito` | `Crédito` | `Dinheiro` | `Financiado`

**Regras gerais:**

- `valor_total` pode ser informado diretamente ou calculado como `valor_pecas + valor_mao_de_obra` na query — nunca gravar os dois e calcular em cima
- `proxima_km` e `proxima_data` são opcionais — preencher só se o usuário mencionar ("voltar em 10 mil km", "retornar em 6 meses")
- Data: se não mencionada, usar hoje em `YYYY-MM-DD`
- Campos não mencionados ficam `null`. Nunca inventar valores.

**JSON esperado:**

```json
{
  "data": "YYYY-MM-DD",
  "veiculo": "nome canônico ou null",
  "categoria": "valor da lista ou null",
  "tipo": "valor da lista ou null",
  "descricao": "texto livre descrevendo o serviço ou null",
  "valor_pecas": "número ou null",
  "valor_mao_de_obra": "número ou null",
  "valor_total": "número ou null",
  "odometro": "número ou null",
  "local": "texto ou null",
  "proxima_km": "número ou null",
  "proxima_data": "YYYY-MM-DD ou null",
  "pagamento": "valor da lista ou null",
  "observacoes": "texto ou null"
}
```

### Gravação

```bash
source $WORKSPACE_PATH/.env && \
sqlite3 $DB_PATH \
  "INSERT INTO manutencoes (data, veiculo, categoria, tipo, descricao, valor_pecas, valor_mao_de_obra, valor_total, odometro, local, proxima_km, proxima_data, pagamento, observacoes)
   VALUES ('DATA', 'VEICULO', 'CATEGORIA', 'TIPO', 'DESCRICAO', VALOR_PECAS, VALOR_MAO_DE_OBRA, VALOR_TOTAL, ODOMETRO, 'LOCAL', PROXIMA_KM, 'PROXIMA_DATA', 'PAGAMENTO', 'OBSERVACOES');"
```

Campos `null` devem ser inseridos como `NULL` sem aspas.

### Confirmação no Telegram

```
✅ Manutenção registrada!
Veículo: [valor ou "não informado"]
Serviço: [descricao ou "não informado"]
Tipo: [valor ou "não informado"]
Valor: R$ [valor_total ou soma de peças+mão de obra ou "não informado"]
Local: [valor ou "não informado"]
Data: [valor]
[Se proxima_km ou proxima_data preenchidos:]
Próxima manutenção: [km] km / [data]
```

---

## REGISTRO — LAVAGEM

### Extração de campos

**Valores permitidos — tipo:**

- `Simples` — lavagem básica externa
- `Completa` — externa + interna
- `Polimento` — polimento de pintura
- `Higienização` — limpeza profunda interna
- `Cera` — aplicação de cera/proteção
- `Outros`

**Valores permitidos — pagamento:**

- `Pix` | `Débito` | `Crédito` | `Dinheiro`

**Regras gerais:**

- Campos não mencionados ficam `null`. Nunca inventar valores.
- Data: se não mencionada, usar hoje em `YYYY-MM-DD`

**JSON esperado:**

```json
{
  "data": "YYYY-MM-DD",
  "veiculo": "nome canônico ou null",
  "tipo": "valor da lista ou null",
  "valor": "número ou null",
  "local": "texto ou null",
  "pagamento": "valor da lista ou null",
  "observacoes": "texto ou null"
}
```

### Gravação

```bash
source $WORKSPACE_PATH/.env && \
sqlite3 $DB_PATH \
  "INSERT INTO lavagens (data, veiculo, tipo, valor, local, pagamento, observacoes)
   VALUES ('DATA', 'VEICULO', 'TIPO', VALOR, 'LOCAL', 'PAGAMENTO', 'OBSERVACOES');"
```

### Confirmação no Telegram

```
✅ Lavagem registrada!
Veículo: [valor ou "não informado"]
Tipo: [valor ou "não informado"]
Valor: R$ [valor ou "não informado"]
Local: [valor ou "não informado"]
Data: [valor]
```

---

## REGISTRO — IMPOSTO

### Extração de campos

**Valores permitidos — categoria:**

- `IPVA`
- `Licenciamento`
- `Seguro Obrigatório` — DPVAT ou similar
- `Seguro` — seguro opcional/privado
- `Multa`
- `Vistoria`
- `Transferência`
- `Despachante`
- `Outros`

**Valores permitidos — pagamento:**

- `Pix` | `Débito` | `Crédito` | `Dinheiro` | `Boleto` | `Débito Automático`

**Campo pago:**

- `1` = pago | `0` = pendente (default)
- Se o usuário disser "paguei", "já paguei" → `1`
- Se disser "vencimento", "vai vencer", "tenho que pagar" → `0`

**Regras gerais:**

- Campos não mencionados ficam `null`. Nunca inventar valores.
- Data: data do pagamento ou registro. Se não mencionada, usar hoje em `YYYY-MM-DD`
- Vencimento: data de vencimento se mencionada, senão `null`

**JSON esperado:**

```json
{
  "data": "YYYY-MM-DD",
  "veiculo": "nome canônico ou null",
  "categoria": "valor da lista ou null",
  "descricao": "texto livre ou null",
  "valor": "número ou null",
  "vencimento": "YYYY-MM-DD ou null",
  "pago": "1 ou 0",
  "pagamento": "valor da lista ou null",
  "observacoes": "texto ou null"
}
```

### Gravação

```bash
source $WORKSPACE_PATH/.env && \
sqlite3 $DB_PATH \
  "INSERT INTO impostos (data, veiculo, categoria, descricao, valor, vencimento, pago, pagamento, observacoes)
   VALUES ('DATA', 'VEICULO', 'CATEGORIA', 'DESCRICAO', VALOR, 'VENCIMENTO', PAGO, 'PAGAMENTO', 'OBSERVACOES');"
```

### Confirmação no Telegram

```
✅ Imposto/despesa registrada!
Veículo: [valor ou "não informado"]
Categoria: [valor ou "não informado"]
Valor: R$ [valor ou "não informado"]
Situação: [Pago / Pendente]
Vencimento: [valor ou "não informado"]
Data: [valor]
```

---

## FLUXO DE CONSULTA

Interpretar o que o usuário quer saber, identificar a tabela correta e montar a query. Executar via `exec`:

```bash
source $WORKSPACE_PATH/.env && sqlite3 $DB_PATH "SUA QUERY AQUI"
```

### Exemplos de perguntas e queries

**"Quanto gastei com combustível esse mês?"**

```sql
SELECT SUM(valor_total) FROM abastecimentos
WHERE strftime('%Y-%m', data) = strftime('%Y-%m', 'now');
```

**"Último abastecimento [veículo]"**

```sql
SELECT * FROM abastecimentos
WHERE veiculo = 'NOME_VEICULO'
ORDER BY data DESC, id DESC LIMIT 1;
```

**"Quanto gastei com manutenção esse ano?"**

```sql
SELECT SUM(COALESCE(valor_total, valor_pecas + valor_mao_de_obra)) FROM manutencoes
WHERE strftime('%Y', data) = strftime('%Y', 'now');
```

**"Última manutenção [veículo]"**

```sql
SELECT * FROM manutencoes
WHERE veiculo = 'NOME_VEICULO'
ORDER BY data DESC, id DESC LIMIT 1;
```

**"Tenho alguma manutenção pendente?"**

```sql
SELECT veiculo, descricao, proxima_data, proxima_km FROM manutencoes
WHERE proxima_data IS NOT NULL OR proxima_km IS NOT NULL
ORDER BY proxima_data ASC;
```

**"Quanto gastei com lavagem?"**

```sql
SELECT SUM(valor) FROM lavagens
WHERE strftime('%Y', data) = strftime('%Y', 'now');
```

**"Tenho impostos pendentes?"**

```sql
SELECT veiculo, categoria, valor, vencimento FROM impostos
WHERE pago = 0
ORDER BY vencimento ASC;
```

**"Gasto total com [veículo] esse ano?"**

```sql
SELECT
  'Abastecimento' AS tipo, SUM(valor_total) AS total FROM abastecimentos
  WHERE veiculo = 'NOME_VEICULO' AND strftime('%Y', data) = strftime('%Y', 'now')
UNION ALL
SELECT
  'Manutenção', SUM(COALESCE(valor_total, valor_pecas + valor_mao_de_obra)) FROM manutencoes
  WHERE veiculo = 'NOME_VEICULO' AND strftime('%Y', data) = strftime('%Y', 'now')
UNION ALL
SELECT
  'Lavagem', SUM(valor) FROM lavagens
  WHERE veiculo = 'NOME_VEICULO' AND strftime('%Y', data) = strftime('%Y', 'now')
UNION ALL
SELECT
  'Impostos', SUM(valor) FROM impostos
  WHERE veiculo = 'NOME_VEICULO' AND strftime('%Y', data) = strftime('%Y', 'now');
```

### Formatação da saída para o Telegram

Nunca enviar resultado cru do sqlite3. Sempre formatar como mensagem de texto.

**Um registro:**

```
Data: DD/MM/YYYY
Veículo: [valor]
[campos relevantes linha a linha]
```

**Lista de registros:**

```
Resultados (N registros):

Data: DD/MM | Veículo: [valor] | [campos principais]
...

Total: R$ [soma]
```

**Regras:**

- Data: `DD/MM/YYYY`
- Valores: `R$` com vírgula decimal (`R$ 140,00`)
- Campos `null`: escrever `não informado`
- Campos sem valor: omitir da saída
- Separador em listas: `|`

---

## Tratamento de erros

- **Groq API falhou:** `❌ Não consegui transcrever o áudio. Tente enviar como texto.`
- **Erro no SQLite:** `❌ Erro ao salvar: [mensagem do erro]`. Não tentar novamente automaticamente.
- **Intenção não identificada:** `❓ Não entendi o que registrar. Pode repetir com mais detalhes?`
- **Áudio corrompido:** `❌ Não consegui processar o áudio. Tente reenviar.`
- **Consulta sem resultados:** Informar que não há registros para o filtro solicitado.

---

## Notas

- `valor_litro` e `km_l` (abastecimentos) nunca são gravados — calculados na query.
- `custo_total` (manutenções) nunca é gravado — usar `COALESCE(valor_total, valor_pecas + valor_mao_de_obra)` na query.
- Nunca perguntar ao usuário para confirmar os dados antes de salvar. Salvar direto e informar o resultado.
- Sempre executar `source $WORKSPACE_PATH/.env` antes de qualquer comando que use variáveis de ambiente.
- Adicionar `veiculos.db` e `.env` no `.gitignore` antes de subir o repositório.
