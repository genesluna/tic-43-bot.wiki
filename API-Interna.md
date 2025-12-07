# API Interna

Documentação detalhada das classes e métodos dos módulos.

---

## utils/api.py

### OpenRouterClient

Cliente HTTP para comunicação com a API OpenRouter.

```python
from utils.api import OpenRouterClient

# Uso básico
with OpenRouterClient() as client:
    response = client.send_message(messages)
    print(response.text)

# Com streaming
with OpenRouterClient() as client:
    for chunk in client.send_message_stream(messages):
        print(chunk, end="")
```

**Métodos:**

| Método | Descrição |
|--------|-----------|
| `send_message(messages)` | Envia mensagens e retorna `APIResponse` |
| `send_message_stream(messages)` | Retorna generator com chunks de texto |
| `set_model(model_name)` | Altera o modelo atual |
| `get_model()` | Retorna o modelo atual |
| `shutdown()` | Encerra o cliente graciosamente |

**Atributos de retry:**

| Atributo | Valor |
|----------|-------|
| `INITIAL_BACKOFF` | 1.0s |
| `MAX_BACKOFF` | 30.0s |
| `BACKOFF_MULTIPLIER` | 2.0 |
| `MAX_RETRIES` | 3 |

---

### StreamingResponse

Context manager para respostas em streaming.

```python
with client.send_message_stream(messages) as stream:
    for chunk in stream:
        process(chunk)
```

---

### APIResponse

Dataclass com resultado da API.

```python
@dataclass
class APIResponse:
    text: str           # Texto da resposta
    token_count: int    # Tokens utilizados
```

---

### Exceções

| Exceção | Descrição |
|---------|-----------|
| `APIError` | Erro geral da API |
| `RateLimitError` | Rate limit excedido (HTTP 429) |

---

## utils/config.py

### Config

Singleton para acesso às configurações.

```python
from utils.config import Config

config = Config()
print(config.api_key)      # Chave da API
print(config.model)        # Modelo atual
print(config.system_prompt)# Prompt do sistema
```

**Propriedades:**

| Propriedade | Tipo | Descrição |
|-------------|------|-----------|
| `api_key` | str | OPENROUTER_API_KEY |
| `model` | str | OPENROUTER_MODEL |
| `system_prompt` | str | SYSTEM_PROMPT |
| `response_language` | str | RESPONSE_LANGUAGE |
| `response_length` | str | RESPONSE_LENGTH |
| `response_tone` | str | RESPONSE_TONE |
| `response_format` | str | RESPONSE_FORMAT |
| `max_message_length` | int | MAX_MESSAGE_LENGTH |
| `max_history_size` | int | MAX_HISTORY_SIZE |
| `history_dir` | Path | HISTORY_DIR |
| `stream_response` | bool | STREAM_RESPONSE |
| `log_level` | str | LOG_LEVEL |
| `log_format` | str | LOG_FORMAT |
| `log_file` | str | LOG_FILE |
| `http_timeouts` | Timeout | Timeouts HTTP |

---

## utils/conversation.py

### ConversationManager

Gerencia o histórico de mensagens.

```python
from utils.conversation import ConversationManager

manager = ConversationManager()

# Adicionar mensagens
manager.add_user_message("Olá!")
manager.add_assistant_message("Olá! Como posso ajudar?")

# Obter histórico para API
messages = manager.get_messages()

# Persistência
manager.save_to_file("conversa.json")
manager.load_from_file("conversa.json")

# Gerenciamento
manager.clear()
files = manager.list_history_files()
```

**Métodos:**

| Método | Descrição |
|--------|-----------|
| `add_user_message(content)` | Adiciona mensagem do usuário |
| `add_assistant_message(content)` | Adiciona resposta do assistente |
| `get_messages()` | Retorna lista de mensagens para API |
| `clear()` | Limpa histórico, mantém system prompt |
| `save_to_file(filename=None)` | Salva em JSON |
| `load_from_file(filename)` | Carrega de JSON |
| `list_history_files()` | Lista arquivos salvos |
| `remove_last_user_message()` | Remove última mensagem (rollback) |

---

### Message (TypedDict)

```python
class Message(TypedDict):
    role: str      # "system", "user", "assistant"
    content: str   # Conteúdo da mensagem
```

---

## utils/display.py

### Display

Fachada principal para interface do terminal.

```python
from utils.display import Display

display = Display()

# Exibição
display.show_banner()
display.show_help()
display.show_bot_message("Resposta em **markdown**")
display.show_error("Erro!")
display.show_success("Sucesso!")
display.show_info("Informação")

# Input
user_input = display.prompt_input()

# Spinner
display.start_spinner()
display.update_spinner_tokens(150)
display.stop_spinner()

# Streaming
display.start_streaming()
display.add_streaming_chunk("texto")
full_text = display.stop_streaming()
```

---

### RotatingSpinner

Spinner animado com palavras rotativas.

**Palavras**: Pensando, Analisando, Processando, Refletindo, Raciocinando, Ponderando, Elaborando, Formulando

**Constantes:**

| Constante | Valor |
|-----------|-------|
| `SPINNER_REFRESH_RATE` | 12 Hz |
| `WORD_CHANGE_INTERVAL` | 5.0s |

---

### StreamingTextDisplay

Renderização de texto em tempo real com Markdown.

**Constantes:**

| Constante | Valor |
|-----------|-------|
| `STREAMING_REFRESH_RATE` | 10 Hz |
| `MAX_BUFFER_SIZE` | 1 MB |

---

### ChatCompleter

Autocompletar para readline.

```python
from utils.display import ChatCompleter

completer = ChatCompleter(conversation_manager)
# Integra automaticamente com readline
```

---

## utils/logging_config.py

### setup_logging()

Configura o sistema de logging.

```python
from utils.logging_config import setup_logging

# Usa configurações do ambiente
setup_logging()

# Override de configurações
setup_logging(
    log_level="DEBUG",
    log_format="json",
    log_file="app.log"
)
```

**Parâmetros:**

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `log_level` | str | Nível de logging |
| `log_format` | str | `console` ou `json` |
| `log_file` | str | Caminho do arquivo |

---

**Próximo**: [[Segurança]] - Controles de segurança implementados.
