# Instalação

Guia completo para instalar e configurar o Chatbot TIC43.

---

## Requisitos do Sistema

- **Python**: 3.10 ou superior
- **Sistema Operacional**: Linux, macOS ou Windows
- **Conta OpenRouter**: Chave de API válida ([criar conta](https://openrouter.ai))

---

## Passo a Passo

### 1. Clonar o Repositório

```bash
git clone https://github.com/genesluna/tic-43-bot.git
cd tic-43-bot
```

### 2. Criar Ambiente Virtual

**Linux/macOS:**
```bash
python -m venv venv
source venv/bin/activate
```

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Instalar Dependências

```bash
pip install -r requirements.txt
```

### 4. Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` e adicione sua chave da API:

```env
OPENROUTER_API_KEY=sk-or-v1-sua-chave-aqui
```

### 5. Executar o Chatbot

```bash
python chatbot.py
```

---

## Opções de Linha de Comando

| Opção | Descrição | Exemplo |
|-------|-----------|---------|
| `--help` | Exibe ajuda | `python chatbot.py --help` |
| `--version` | Exibe versão | `python chatbot.py --version` |
| `-m`, `--model` | Define o modelo | `python chatbot.py -m anthropic/claude-3.5-sonnet` |
| `--no-stream` | Desativa streaming | `python chatbot.py --no-stream` |
| `--log-level` | Nível de logging | `python chatbot.py --log-level DEBUG` |
| `--log-file` | Arquivo de log | `python chatbot.py --log-file app.log` |

---

## Verificar Instalação

Após executar `python chatbot.py`, você deve ver:

```
    ████████╗██╗ ██████╗    ██████╗  ██████╗ ████████╗    ██╗  ██╗██████╗
    ╚══██╔══╝██║██╔════╝    ██╔══██╗██╔═══██╗╚══██╔══╝    ██║  ██║╚════██╗
       ██║   ██║██║         ██████╔╝██║   ██║   ██║       ███████║ █████╔╝
       ██║   ██║██║         ██╔══██╗██║   ██║   ██║       ╚════██║ ╚═══██╗
       ██║   ██║╚██████╗    ██████╔╝╚██████╔╝   ██║            ██║██████╔╝
       ╚═╝   ╚═╝ ╚═════╝    ╚═════╝  ╚═════╝    ╚═╝            ╚═╝╚═════╝

    > Chatbot Conversacional com IA Generativa
    > Powered by Vertex
```

---

## Problemas Comuns

### Erro: API Key não configurada

```
Erro: OPENROUTER_API_KEY não está definida
```

**Solução**: Verifique se o arquivo `.env` existe e contém a chave correta.

### Erro: Módulo não encontrado

```
ModuleNotFoundError: No module named 'rich'
```

**Solução**: Ative o ambiente virtual e reinstale as dependências:
```bash
source venv/bin/activate
pip install -r requirements.txt
```

---

**Próximo**: [[Configuração]] - Todas as opções de configuração disponíveis.
