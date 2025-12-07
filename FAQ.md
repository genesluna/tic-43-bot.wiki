# FAQ

Perguntas frequentes e soluções para problemas comuns.

---

## Problemas de Instalação

### Erro: "OPENROUTER_API_KEY não está definida"

**Causa**: A variável de ambiente não foi configurada.

**Solução**:
1. Verifique se o arquivo `.env` existe
2. Confirme que contém `OPENROUTER_API_KEY=sua-chave`
3. Reinicie o terminal após criar/editar o `.env`

---

### Erro: "ModuleNotFoundError: No module named 'rich'"

**Causa**: Dependências não instaladas ou ambiente virtual não ativado.

**Solução**:
```bash
source venv/bin/activate  # Ativar ambiente
pip install -r requirements.txt
```

---

### Erro: "Python 3.10+ required"

**Causa**: Versão do Python inferior a 3.10.

**Solução**:
```bash
python --version  # Verificar versão
# Instale Python 3.10+ do python.org ou via pyenv
```

---

## Problemas de Conexão

### Erro: "Connection timeout"

**Causa**: Conexão lenta ou API indisponível.

**Solução**:
1. Verifique sua conexão com a internet
2. Aumente os timeouts no `.env`:
   ```env
   HTTP_CONNECT_TIMEOUT=30.0
   HTTP_READ_TIMEOUT=180.0
   ```
3. Tente novamente mais tarde

---

### Erro: "Rate limit exceeded" (429)

**Causa**: Muitas requisições em pouco tempo.

**Solução**:
1. Aguarde alguns segundos e tente novamente
2. O sistema possui retry automático com backoff
3. Considere usar um modelo mais rápido

---

### Erro: "TLS handshake failed"

**Causa**: Problema com certificados SSL/TLS.

**Solução**:
1. Atualize os certificados do sistema:
   ```bash
   pip install --upgrade certifi
   ```
2. Verifique se não há proxy interferindo

---

## Problemas com Modelos

### Erro: "Model not found"

**Causa**: Nome do modelo incorreto ou modelo indisponível.

**Solução**:
1. Verifique o nome exato do modelo em [openrouter.ai/models](https://openrouter.ai/models)
2. Use o formato completo: `provider/model-name`
3. Exemplo correto: `anthropic/claude-3.5-sonnet`

---

### Respostas muito lentas

**Causa**: Modelo pesado ou conexão lenta.

**Soluções**:
- Use um modelo mais rápido como `openai/gpt-4o-mini`
- Ative o modo streaming: `/streaming`
- Reduza `MAX_HISTORY_SIZE` para enviar menos contexto

---

### Respostas cortadas

**Causa**: Limite de tokens do modelo atingido.

**Solução**:
1. Faça perguntas mais específicas
2. Use `/limpar` para reiniciar o contexto
3. Reduza `MAX_HISTORY_SIZE` no `.env`

---

## Problemas com Histórico

### Erro ao carregar histórico

**Causa**: Arquivo corrompido ou formato inválido.

**Solução**:
1. Verifique se o arquivo é um JSON válido
2. Confirme que está no diretório `history/`
3. Tente criar um novo histórico

---

### Históricos não aparecem em `/listar`

**Causa**: Diretório incorreto ou vazio.

**Solução**:
1. Verifique se `HISTORY_DIR` está configurado corretamente
2. Confirme que o diretório existe
3. Salve uma conversa com `/salvar` para testar

---

### Não consigo salvar histórico

**Causa**: Permissões de diretório ou disco cheio.

**Solução**:
1. Verifique permissões do diretório `history/`
2. Confirme espaço em disco disponível
3. Tente salvar com nome diferente

---

## Dicas de Uso

### Como obter melhores respostas?

1. **Seja específico**: Perguntas claras geram respostas melhores
2. **Use contexto**: O chatbot lembra da conversa anterior
3. **Experimente modelos**: Cada modelo tem pontos fortes diferentes
4. **Ajuste o tom**: Configure `RESPONSE_TONE` para o estilo desejado

---

### Qual modelo usar?

| Caso de Uso | Modelo Recomendado |
|-------------|-------------------|
| Uso geral | `openai/gpt-4o-mini` |
| Código/Análise | `anthropic/claude-3.5-sonnet` |
| Respostas rápidas | `anthropic/claude-3-haiku` |
| Contexto longo | `google/gemini-pro-1.5` |
| Open source | `meta-llama/llama-3.1-70b-instruct` |

---

### Como economizar tokens?

1. Use `/limpar` quando mudar de assunto
2. Reduza `MAX_HISTORY_SIZE` para manter menos contexto
3. Seja conciso nas perguntas
4. Use modelos econômicos para tarefas simples

---

### Streaming vs Spinner?

| Modo | Quando Usar |
|------|-------------|
| **Streaming** | Ver resposta em tempo real, conversas naturais |
| **Spinner** | Conexões instáveis, preferência por resposta completa |

Alterne com `/streaming`.

---

## Ainda precisa de ajuda?

1. Verifique os logs com `--log-level DEBUG`
2. Consulte a documentação completa na wiki
3. Abra uma issue no [GitHub](https://github.com/genesluna/tic-43-bot/issues)
