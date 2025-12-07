# Arquitetura

Visão técnica da estrutura e organização do projeto.

---

## Estrutura de Diretórios

```
tic-43-bot/
├── chatbot.py              # Ponto de entrada e loop principal
├── utils/
│   ├── __init__.py         # Exportações do pacote
│   ├── api.py              # Cliente HTTP para OpenRouter
│   ├── config.py           # Configurações via ambiente
│   ├── conversation.py     # Gerenciamento de histórico
│   ├── display.py          # Interface do terminal
│   ├── logging_config.py   # Sistema de logging
│   └── version.py          # Versão do projeto
├── tests/
│   ├── conftest.py         # Fixtures compartilhados
│   ├── helpers.py          # Utilitários de teste
│   ├── test_api.py         # Testes do cliente API
│   ├── test_chatbot.py     # Testes do módulo principal
│   ├── test_config.py      # Testes de configuração
│   ├── test_conversation.py# Testes do gerenciador
│   ├── test_display.py     # Testes da interface
│   ├── test_integration.py # Testes de integração
│   └── test_logging_config.py
├── history/                # Conversas salvas (JSON)
├── requirements.txt        # Dependências de produção
├── requirements-dev.txt    # Dependências de desenvolvimento
└── .env.example            # Template de configuração
```

---

## Fluxo de Dados

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Usuário   │────▶│  chatbot.py  │────▶│ ConversationMgr │
│  (Terminal) │     │  (Main Loop) │     │   (Histórico)   │
└─────────────┘     └──────────────┘     └─────────────────┘
       ▲                   │                      │
       │                   ▼                      ▼
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Display   │◀────│   Config     │     │ OpenRouterClient│
│   (Rich)    │     │  (Ambiente)  │     │     (API)       │
└─────────────┘     └──────────────┘     └─────────────────┘
                                                  │
                                                  ▼
                                         ┌─────────────────┐
                                         │   OpenRouter    │
                                         │   (LLM API)     │
                                         └─────────────────┘
```

---

## Módulos

### chatbot.py

Ponto de entrada da aplicação. Responsabilidades:

- Parse de argumentos de linha de comando
- Exibição do banner inicial
- Loop principal de input/output
- Delegação de comandos para o handler
- Gerenciamento do ciclo de vida do cliente

**Enum `CommandResult`**: `CONTINUE`, `EXIT`, `NOT_COMMAND`, `TOGGLE_STREAM`

---

### utils/api.py

Cliente HTTP para comunicação com a API OpenRouter.

**Classes principais:**
- `OpenRouterClient` - Cliente com retry, streaming e TLS
- `StreamingResponse` - Context manager para streaming
- `APIResponse` - Dataclass com texto e contagem de tokens
- `APIError`, `RateLimitError` - Exceções customizadas

**Características:**
- Retry com exponential backoff (1s → 30s, 3 tentativas)
- TLS 1.2+ obrigatório
- Thread-safe com locks

---

### utils/config.py

Configuração via variáveis de ambiente.

**Classe `Config`**: Singleton com propriedades lazy-loaded e thread-safe.

**Descriptor `_ThreadSafeCachedProperty`**: Garante avaliação atômica na primeira leitura.

---

### utils/conversation.py

Gerenciamento do histórico de mensagens.

**Classe `ConversationManager`**:
- Adiciona mensagens do usuário e assistente
- Mantém limite de histórico configurável
- Serializa/deserializa para JSON
- Escrita atômica de arquivos

---

### utils/display.py

Interface rica do terminal usando a biblioteca Rich.

**Classes:**
- `Display` - Fachada principal para toda a UI
- `RotatingSpinner` - Animação de loading com contagem de tokens
- `StreamingTextDisplay` - Renderização em tempo real
- `ChatCompleter` - Autocompletar para readline

---

### utils/logging_config.py

Sistema de logging estruturado.

**Formatadores:**
- `ConsoleFormatter` - Saída colorida para terminal
- `StructuredFormatter` - JSON para produção

---

## Dependências

| Pacote | Versão | Função |
|--------|--------|--------|
| `httpx` | 0.28.1 | Cliente HTTP assíncrono |
| `python-dotenv` | 1.2.1 | Carregamento de `.env` |
| `rich` | 14.2.0 | Interface rica do terminal |

Todas as versões são fixas para reprodutibilidade e segurança.

---

**Próximo**: [[API-Interna]] - Documentação detalhada das classes e métodos.
