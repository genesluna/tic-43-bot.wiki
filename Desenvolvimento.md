# Desenvolvimento

Guia para contribuir com o projeto e executar testes.

---

## Setup do Ambiente

```bash
# Clone o repositório
git clone https://github.com/genesluna/tic-43-bot.git
cd tic-43-bot

# Crie ambiente virtual
python -m venv venv
source venv/bin/activate

# Instale dependências de produção e desenvolvimento
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Configure o ambiente
cp .env.example .env
# Edite .env com sua OPENROUTER_API_KEY
```

---

## Executando Testes

```bash
# Executar todos os testes
pytest tests/ -v

# Executar arquivo específico
pytest tests/test_api.py -v

# Executar teste específico
pytest tests/test_api.py::TestOpenRouterClient::test_set_model -v

# Com cobertura
pytest tests/ -v --cov=utils --cov=chatbot --cov-report=term-missing

# Com relatório HTML
pytest tests/ -v --cov=utils --cov=chatbot --cov-report=html
```

---

## Métricas de Qualidade

| Métrica | Valor |
|---------|-------|
| Total de testes | 338 |
| Cobertura | 91%+ |
| Arquivos de teste | 9 |

---

## Estrutura de Testes

```
tests/
├── conftest.py           # Fixtures compartilhados
├── helpers.py            # Utilitários (MockStreamingResponse)
├── test_api.py           # Cliente API
├── test_chatbot.py       # Módulo principal
├── test_config.py        # Configuração
├── test_conversation.py  # Gerenciador de conversa
├── test_display.py       # Interface do terminal
├── test_integration.py   # Testes de integração
└── test_logging_config.py# Sistema de logging
```

---

## Test Helpers

### MockStreamingResponse

Para testes de streaming:

```python
from tests.helpers import create_mock_stream

# Criar mock de streaming
mock_client.send_message_stream.return_value = create_mock_stream([
    "chunk1",
    "chunk2",
    "chunk3"
])
```

---

## Padrões de Código

### Type Annotations

Todas as funções e métodos devem ter type hints:

```python
def add_user_message(self, content: str) -> None:
    ...

def get_messages(self) -> List[Message]:
    ...
```

### Docstrings

Docstrings em português brasileiro:

```python
def save_to_file(self, filename: str | None = None) -> str:
    """
    Salva o histórico da conversa em um arquivo JSON.
    
    Args:
        filename: Nome do arquivo (opcional, gera automático se None)
        
    Returns:
        Caminho completo do arquivo salvo
        
    Raises:
        ConversationLoadError: Se houver erro ao salvar
    """
```

### Lazy Logging

Use formatação lazy, não f-strings:

```python
# Correto
logger.info("Mensagem enviada: %s", message_id)
logger.debug("Tokens: %d", token_count)

# Incorreto
logger.info(f"Mensagem enviada: {message_id}")
```

### Thread-Safety

Use locks para recursos compartilhados:

```python
class MyClass:
    def __init__(self):
        self._lock = threading.Lock()
        self._data = []
    
    def add(self, item):
        with self._lock:
            self._data.append(item)
```

### __repr__

Todas as classes devem ter `__repr__`:

```python
def __repr__(self) -> str:
    return f"OpenRouterClient(model={self._model!r})"
```

---

## Fluxo de Contribuição

1. **Fork** o repositório
2. **Clone** seu fork
3. **Crie uma branch** para sua feature
   ```bash
   git checkout -b feature/minha-feature
   ```
4. **Implemente** suas alterações
5. **Execute os testes**
   ```bash
   pytest tests/ -v
   ```
6. **Verifique a cobertura**
   ```bash
   pytest tests/ -v --cov=utils --cov=chatbot
   ```
7. **Commit** suas alterações
   ```bash
   git commit -m "feat: adiciona minha feature"
   ```
8. **Push** para seu fork
   ```bash
   git push origin feature/minha-feature
   ```
9. **Abra um Pull Request**

---

## Convenções de Commit

Siga o padrão [Conventional Commits](https://www.conventionalcommits.org/):

| Tipo | Descrição |
|------|-----------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `docs` | Documentação |
| `style` | Formatação |
| `refactor` | Refatoração |
| `test` | Testes |
| `chore` | Manutenção |

**Exemplos:**
```
feat: adiciona comando /exportar
fix: corrige timeout em conexões lentas
docs: atualiza README com novos comandos
test: adiciona testes para rate limiting
```

---

## Debugging

### Ativar logs de debug

```bash
python chatbot.py --log-level DEBUG
```

### Salvar logs em arquivo

```bash
python chatbot.py --log-level DEBUG --log-file debug.log
```

### Logs em JSON (para análise)

```bash
LOG_FORMAT=json python chatbot.py --log-level DEBUG
```

---

**Próximo**: [[FAQ]] - Perguntas frequentes e troubleshooting.
