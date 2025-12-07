# Configuração

Todas as configurações são feitas via variáveis de ambiente no arquivo `.env`.

---

## Variáveis de Ambiente

### Obrigatórias

| Variável | Descrição |
|----------|-----------|
| `OPENROUTER_API_KEY` | Chave da API OpenRouter. Obtenha em [openrouter.ai](https://openrouter.ai) |

### Modelo e Comportamento

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `OPENROUTER_MODEL` | Modelo de IA a ser usado | `openai/gpt-4o-mini` |
| `SYSTEM_PROMPT` | Persona/instruções do chatbot | `Você é um assistente virtual útil...` |
| `RESPONSE_LANGUAGE` | Idioma das respostas | `português` |
| `RESPONSE_LENGTH` | Tamanho das respostas | `conciso` |
| `RESPONSE_TONE` | Tom/estilo das respostas | `amigável` |
| `RESPONSE_FORMAT` | Formato do texto | `markdown` |

### Limites

| Variável | Descrição | Padrão | Máximo |
|----------|-----------|--------|--------|
| `MAX_MESSAGE_LENGTH` | Limite de caracteres por mensagem (UX) | `10000` | `100000` |
| `MAX_HISTORY_SIZE` | Máximo de pares de conversa mantidos | `25` | `500` |
| `HISTORY_DIR` | Diretório para salvar históricos | `./history` | - |

### Streaming

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `STREAM_RESPONSE` | Modo streaming habilitado | `true` |

### Logging

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `LOG_LEVEL` | Nível de logging (`DEBUG`, `INFO`, `WARNING`, `ERROR`) | `WARNING` |
| `LOG_FORMAT` | Formato do log (`console` ou `json`) | `console` |
| `LOG_FILE` | Caminho do arquivo de log (opcional) | - |

### Timeouts HTTP

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `HTTP_CONNECT_TIMEOUT` | Timeout de conexão (segundos) | `10.0` |
| `HTTP_READ_TIMEOUT` | Timeout de leitura (segundos) | `90.0` |
| `HTTP_WRITE_TIMEOUT` | Timeout de escrita (segundos) | `10.0` |
| `HTTP_POOL_TIMEOUT` | Timeout do pool de conexões (segundos) | `10.0` |

---

## Exemplos de Configuração

### Assistente Técnico Formal

```env
OPENROUTER_API_KEY=sk-or-v1-sua-chave
OPENROUTER_MODEL=anthropic/claude-3.5-sonnet
SYSTEM_PROMPT=Você é um especialista em tecnologia.
RESPONSE_LENGTH=detalhado
RESPONSE_TONE=técnico
RESPONSE_FORMAT=markdown
```

### Assistente Casual em Inglês

```env
OPENROUTER_API_KEY=sk-or-v1-sua-chave
OPENROUTER_MODEL=openai/gpt-4o
SYSTEM_PROMPT=You are a friendly assistant.
RESPONSE_LANGUAGE=inglês
RESPONSE_LENGTH=conciso
RESPONSE_TONE=casual
RESPONSE_FORMAT=texto
```

### Modo Debug com Logs

```env
OPENROUTER_API_KEY=sk-or-v1-sua-chave
LOG_LEVEL=DEBUG
LOG_FORMAT=json
LOG_FILE=chatbot.log
```

---

## Modelos Disponíveis

Alguns modelos populares via OpenRouter:

| Modelo | Descrição |
|--------|-----------|
| `openai/gpt-4o-mini` | Rápido e econômico (padrão) |
| `openai/gpt-4o` | Mais capaz, multimodal |
| `anthropic/claude-3.5-sonnet` | Excelente para código e análise |
| `anthropic/claude-3-haiku` | Rápido e econômico |
| `meta-llama/llama-3.1-70b-instruct` | Open source, alta qualidade |
| `google/gemini-pro-1.5` | Contexto longo (1M tokens) |

Consulte a [lista completa](https://openrouter.ai/models) no OpenRouter.

---

**Próximo**: [[Comandos]] - Referência completa de comandos do chatbot.
