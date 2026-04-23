# Workflow Automotivo

Workflow em markdown pra registrar e consultar gastos com veículos via Telegram, usando OpenClaw como agente local.

Manda um áudio ou texto pro bot e ele registra no banco. Pede um relatório e ele responde na hora.

## O que registra

- Abastecimentos
- Manutenções
- Lavagens
- Impostos e despesas burocráticas (IPVA, licenciamento, multa, seguro...)

## Como funciona

O OpenClaw lê o workflow em markdown e sabe o que fazer dependendo do que você manda pelo Telegram. Áudio passa pelo Groq Whisper antes de ser processado caso deseje controlar o openclaw dessa forma. Tudo vai pra um SQLite local com tabelas e queries definidas no próprio workflow, o que evita alucinação nos dados.

Você consegue perguntar coisas como:

- Quanto gastei com combustível esse mês?
- Qual foi a última manutenção da moto?
- Tenho impostos pendentes?
- Quanto gastei no total com o carro esse ano?

## Stack

- [OpenClaw](https://openclaw.ai) rodando local
- Telegram como interface
- [Groq API](https://console.groq.com) pra transcrição de áudio (whisper-large-v3-turbo)
- SQLite pra armazenamento local
- Qualquer modelo via OpenRouter

## Pré-requisitos

- OpenClaw instalado e configurado
- Bot no Telegram criado via BotFather e conectado ao OpenClaw
- Conta na Groq API (gratuito)
- SQLite instalado

## Configuração

Crie um arquivo `.env` na raiz do workspace do OpenClaw:

```env
GROQ_API_KEY=sua_chave_aqui
WORKSPACE_PATH=/caminho/para/seu/workspace
DB_PATH=/caminho/para/seu/workspace/veiculos.db
```

Crie o banco de dados rodando no terminal:

```bash
sqlite3 $DB_PATH
```

Cole o schema que está no início do arquivo `Veiculos_WORKFLOW.md` e saia com `.quit`.

Copie o arquivo `Veiculos_WORKFLOW.md` pro workspace do OpenClaw e referencie no seu `MEMORY.md`:

```
Quando o assunto for veículo, carro, moto, abastecimento, manutenção, lavagem ou imposto, leia o arquivo Veiculos_WORKFLOW.md na íntegra antes de responder.
```

Edite a tabela de veículos no workflow com os seus próprios veículos e apelidos antes de usar.

## Estrutura do banco

Quatro tabelas: `abastecimentos`, `manutencoes`, `lavagens`, `impostos`. Os schemas completos estão no workflow.

Campos como `valor_litro` e `km/l` nunca são gravados, sempre calculados na consulta.

## .gitignore

Se for versionar seu workspace, adicione:

```
.env
veiculos.db
```

## Limitação conhecida

O OpenClaw consome muito token comparado a uma aplicação com código puro. Modelos gratuitos funcionam pra testes e ajustes finos, mas pra uso contínuo vale usar um modelo pago mais barato como o MiniMax 2.7 via OpenRouter.
