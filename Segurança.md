# Segurança

Controles de segurança implementados no projeto.

---

## Visão Geral

O projeto implementa múltiplas camadas de segurança para proteger dados do usuário, credenciais e integridade do sistema.

---

## Controles Implementados

| Controle | Localização | Descrição |
|----------|-------------|-----------|
| **TLS 1.2+** | `api.py` | Versão mínima de TLS obrigatória |
| **Mascaramento de credenciais** | `api.py` | API keys ocultadas em logs |
| **Sanitização de erros** | `api.py` | Credenciais removidas de mensagens de erro |
| **Sanitização de logs** | `api.py` | Caracteres de controle removidos |
| **Validação de entrada** | `api.py`, `config.py` | Limites de tamanho e tipos |
| **Proteção path traversal** | `conversation.py` | Sanitização de nomes de arquivo |
| **Rejeição de symlinks** | `conversation.py` | Links simbólicos não permitidos |
| **Escrita atômica** | `conversation.py` | Arquivos temporários para prevenir corrupção |
| **Validação de diretório** | `config.py` | HISTORY_DIR restrito ao projeto |
| **Dependências fixas** | `requirements.txt` | Versões pinadas |
| **Correlação de logs** | `api.py` | Request IDs para rastreabilidade |
| **Thread-safety** | Vários | Locks para operações concorrentes |

---

## Detalhes de Implementação

### TLS 1.2+

Todas as conexões HTTPS exigem TLS 1.2 ou superior.

```python
# utils/api.py
ssl_context = ssl.create_default_context()
ssl_context.minimum_version = ssl.TLSVersion.TLSv1_2
```

---

### Mascaramento de Credenciais

API keys são mascaradas em logs e mensagens de erro.

```python
# Entrada: sk-or-v1-abc123...xyz789
# Saída:   sk-o****z789
```

**Implementação**: `_get_masked_key()` em `api.py`

---

### Sanitização de Erros

Mensagens de erro são limpas antes de exibição.

```python
# _sanitize_error_message() remove:
# - API keys completas
# - Tokens de autenticação
# - Headers sensíveis
```

---

### Sanitização de Logs

Caracteres de controle são removidos de logs.

```python
# _sanitize_for_logging() remove:
# - Caracteres de controle (0x00-0x1F)
# - Sequências de escape ANSI
# - Caracteres não-imprimíveis
```

---

### Validação de Entrada

Limites rigorosos para entrada de dados.

| Limite | Valor | Localização |
|--------|-------|-------------|
| Mensagem (UX) | 10.000 chars | `config.py` |
| Mensagem (API) | 100.000 chars | `api.py` |
| Histórico | 500 pares | `config.py` |
| Arquivo de histórico | 10 MB | `conversation.py` |

---

### Proteção contra Path Traversal

Nomes de arquivo são sanitizados.

```python
# utils/conversation.py
filename = os.path.basename(filename)  # Remove paths
filename = re.sub(r'[^\w\-.]', '_', filename)  # Caracteres seguros
```

**Bloqueado:**
- `../../../etc/passwd`
- `/absolute/path/file.json`
- `file; rm -rf /`

---

### Rejeição de Symlinks

Links simbólicos não são seguidos.

```python
# utils/conversation.py
if path.is_symlink():
    raise ConversationLoadError("Symlinks não permitidos")
```

---

### Escrita Atômica

Arquivos são escritos atomicamente para prevenir corrupção.

```python
# Processo:
# 1. Criar arquivo temporário
# 2. Escrever conteúdo
# 3. fsync() para garantir gravação
# 4. shutil.move() para substituir atomicamente
```

---

### Validação de Diretório

`HISTORY_DIR` deve estar dentro do diretório do projeto.

```python
# config.py
# Valida que o caminho não escapa do projeto
# Previne escrita em locais arbitrários
```

---

### Dependências Fixas

Todas as dependências têm versões específicas.

```
# requirements.txt
httpx==0.28.1
python-dotenv==1.2.1
rich==14.2.0
```

**Benefícios:**
- Reprodutibilidade
- Proteção contra supply chain attacks
- Builds determinísticos

---

### Correlação de Logs

Cada request tem um ID único para rastreabilidade.

```python
request_id = _generate_request_id()  # "abc12345"
logger.info("Request %s: enviando mensagem", request_id)
```

---

## Boas Práticas para Usuários

1. **Nunca compartilhe sua API key**
2. **Mantenha o `.env` fora do controle de versão** (já está no `.gitignore`)
3. **Use variáveis de ambiente em produção** ao invés de arquivos
4. **Atualize dependências regularmente** para patches de segurança
5. **Revise históricos salvos** antes de compartilhar

---

## Relatando Vulnerabilidades

Se encontrar uma vulnerabilidade de segurança:

1. **Não abra uma issue pública**
2. Entre em contato diretamente com o mantenedor
3. Forneça detalhes para reprodução
4. Aguarde confirmação antes de divulgar

---

**Próximo**: [[Desenvolvimento]] - Guia de contribuição e testes.
