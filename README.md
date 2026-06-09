# BART - Bash Assistant with Real-time Transformations

Uma assistente inteligente para ajudar iniciantes em Linux a aprender e corrigir comandos bash automaticamente usando inteligência artificial.

## 🎯 Objetivo

BART utiliza IA para:
- ✅ **Corrigir** erros de digitação em comandos bash
- ✅ **Explicar** o que cada comando faz em linguagem simples
- ✅ **Sugerir** alternativas mais seguras
- ✅ **Educar** usuários iniciantes sobre linux

## 🚀 Funcionalidades

### Correção Inteligente
- Detecta erros de digitação
- Sugere correções usando GPT-4
- Valida sintaxe bash

### Explicação Didática
- Explica em português
- Mostra exemplos práticos
- Avisa sobre riscos

### Interface Amigável
- CLI interativa
- Histórico de comandos
- Formatação colorida

## 🛠️ Tech Stack

- Python 3.9+
- Typer + Rich (CLI)
- OpenAI GPT-4
- SQLite (histórico)

## 📋 Instalação

```bash
# Clonar repositório
git clone https://github.com/Leandrolrb/Bart---inteligente.git
cd Bart---inteligente

# Criar ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows

# Instalar dependências
pip install -r requirements.txt

# Configurar API key
cp .env.example .env
# Editar .env com sua chave OpenAI
```

## 💻 Como Usar

```bash
python -m bart.main
```

Exemplo interativo:
```
>>> lss -la
🤖 BART detected an error!
❌ Incorrect: lss -la
✅ Corrected: ls -la

📚 Explanation:
"ls" lista o conteúdo de diretórios. As flags "-la" significam:
- "-l": formato de lista detalhado
- "-a": mostrar arquivos ocultos

Execute? [y/n]: y
```

## 📁 Estrutura do Projeto

```
Bart---inteligente/
├── src/
│   └── bart/
│       ├── __init__.py
│       ├── main.py
│       ├── ai_corrector.py
│       ├── command_validator.py
│       ├── cli.py
│       ├── storage.py
│       └── config.py
├── tests/
├── requirements.txt
├── setup.py
└── .env.example
```

## 🔐 Configuração

Crie um arquivo `.env`:

```env
OPENAI_API_KEY=sua_chave_aqui
OPENAI_MODEL=gpt-4
BART_DEBUG=false
BART_HISTORY_MAX=100
```

## 📝 Licença

MIT

## 👨‍💻 Autor

Leandro RB

---

**Status**: Em desenvolvimento 🚧
