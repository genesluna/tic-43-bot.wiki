# Chatbot Conversacional com IA

**Projeto de Conclusão do Curso TIC-43**

Desenvolvido como trabalho de conclusão do curso **TIC 43 - Capacitação Tecnológica em Visão Computacional e Inteligência Artificial Generativa**, oferecido pelo [Instituto Vertex](https://www.vertex.org.br/tic-43/).

Um chatbot interativo via terminal que utiliza modelos de IA generativa através da API [OpenRouter](https://openrouter.ai) para manter conversas contextualizadas.

---

## Principais Funcionalidades

| Recurso                  | Descrição                                                       |
| ------------------------ | --------------------------------------------------------------- |
| **Interface Rica**       | Terminal com formatação colorida e suporte a Markdown           |
| **Multi-modelo**         | Compatível com GPT-4, Claude, Llama e outros via OpenRouter     |
| **Contexto Persistente** | Mantém histórico da conversa para respostas contextualizadas    |
| **Streaming**            | Modo streaming ou contagem de tokens animada (configurável)     |
| **Retry Inteligente**    | Recuperação automática de erros de rede com backoff exponencial |
| **Personalizável**       | System prompt, idioma, tom e formato configuráveis              |
| **Salvamento**           | Exporta conversas para JSON com nome personalizado              |
| **Autocompletar**        | Tab para completar comandos e nomes de arquivo                  |
| **Segurança**            | TLS 1.2+, validação de entrada, proteção contra path traversal  |

---

## Quick Start

```bash
# 1. Clone e configure
git clone https://github.com/genesluna/tic-43-bot.git
cd tic-43-bot

# 2. Instale dependências
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# 3. Configure e execute
cp .env.example .env
# Edite .env com sua OPENROUTER_API_KEY
python chatbot.py
```

---

## Navegação da Wiki

| Página | Descrição |
|--------|-----------|
| [[Instalação]] | Guia completo de instalação e configuração inicial |
| [[Configuração]] | Todas as variáveis de ambiente e opções |
| [[Comandos]] | Referência completa de comandos do chatbot |
| [[Arquitetura]] | Visão técnica do projeto e estrutura |
| [[API-Interna]] | Documentação dos módulos e classes |
| [[Segurança]] | Controles de segurança implementados |
| [[Desenvolvimento]] | Guia de contribuição e testes |
| [[FAQ]] | Perguntas frequentes e troubleshooting |

---

## Requisitos

- Python 3.10 ou superior
- Conta e chave de API do [OpenRouter](https://openrouter.ai)

---

## Informações do Projeto

| Item | Valor |
|------|-------|
| Versão | 1.0.0 |
| Testes | 338 testes |
| Cobertura | 91%+ |
| Licença | Educacional |
