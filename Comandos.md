# Comandos

Referência completa de todos os comandos disponíveis no chatbot.

---

## Resumo

| Comando | Alternativa | Descrição |
|---------|-------------|-----------|
| `sair` | `exit`, `quit` | Encerra o chatbot |
| `/limpar` | `/clear` | Limpa o histórico da conversa |
| `/salvar [nome]` | `/save [nome]` | Salva histórico em arquivo |
| `/listar` | `/list` | Lista históricos salvos |
| `/carregar <arquivo>` | `/load <arquivo>` | Carrega histórico de arquivo |
| `/ajuda` | `/help` | Mostra comandos disponíveis |
| `/modelo [nome]` | `/model [nome]` | Mostra ou altera modelo |
| `/streaming` | `/stream` | Alterna modo streaming |

---

## Detalhes dos Comandos

### Sair do Chatbot

```
sair
exit
quit
```

Encerra a sessão e exibe mensagem de despedida.

---

### Limpar Histórico

```
/limpar
/clear
```

Remove todas as mensagens do histórico atual, mantendo apenas o system prompt.

---

### Salvar Conversa

```
/salvar
/salvar minha-conversa
/save nome-personalizado
```

Salva o histórico atual em um arquivo JSON no diretório `history/`.

- Sem argumento: gera nome automático com timestamp (ex: `conversa_20240115_143052.json`)
- Com argumento: usa o nome fornecido (ex: `minha-conversa.json`)

---

### Listar Históricos

```
/listar
/list
```

Exibe todos os arquivos de histórico salvos no diretório `history/`.

---

### Carregar Histórico

```
/carregar arquivo.json
/load minha-conversa.json
```

Carrega um histórico salvo anteriormente.

**Dica**: Use **Tab** para autocompletar o nome do arquivo!

---

### Ajuda

```
/ajuda
/help
```

Exibe a lista de comandos disponíveis com descrições.

---

### Modelo

```
/modelo
/modelo anthropic/claude-3.5-sonnet
/model openai/gpt-4o
```

- Sem argumento: exibe o modelo atual
- Com argumento: altera para o modelo especificado

---

### Streaming

```
/streaming
/stream
```

Alterna entre os modos de resposta:

- **Streaming ON**: Texto aparece em tempo real enquanto é gerado
- **Streaming OFF**: Mostra spinner animado com contagem de tokens

---

## Autocompletar

O chatbot suporta autocompletar com a tecla **Tab**:

- **Comandos**: Digite `/` e pressione Tab para ver sugestões
- **Arquivos**: No comando `/carregar`, Tab completa nomes de arquivos do histórico

---

## Exemplo de Sessão

```
> Olá! Como você está?

Olá! Estou bem, obrigado por perguntar. Como posso ajudá-lo hoje?

> /salvar conversa-teste

Histórico salvo em: history/conversa-teste.json

> /listar

Históricos salvos:
  • conversa-teste.json
  • conversa_20240115_100000.json

> /modelo anthropic/claude-3.5-sonnet

Modelo alterado para: anthropic/claude-3.5-sonnet

> sair

Até logo!
```

---

**Próximo**: [[Arquitetura]] - Visão técnica do projeto.
