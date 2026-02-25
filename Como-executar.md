# Como executar o código

## Pré-requisitos

- Python 3.9+
- Conta no GitHub com **Personal Access Token** (permissão para API GraphQL)

## Passo a passo

**1. Ambiente virtual e dependências** (na raiz do projeto):

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

No Windows: `.venv\Scripts\pip` no lugar de `.venv/bin/pip`.

**2. Token:** copie `.env.example` para `.env` na raiz e preencha:

```
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
```

**3. Rodar o script (Sprint 1):**

- Com o venv ativado: `python src/main.py`
- Sem ativar: `.venv/bin/python src/main.py` (Linux/macOS) ou `.venv\Scripts\python src/main.py` (Windows)

## Como funciona o ambiente virtual

- **`python3 -m venv .venv`** — Cria `.venv` com Python e pip isolados. O Python do sistema não é alterado.
- **`.venv/bin/pip install -r requirements.txt`** — Instala dependências só dentro de `.venv`.
- **`.env` (na raiz)** — O script lê `GITHUB_TOKEN` daqui para autenticar na API.
- **`.venv/bin/python src/main.py`** — Roda o script com o Python do venv (que já tem as libs).

Use sempre os binários dentro de `.venv` para as dependências ficarem só neste projeto.

[← Voltar ao início](Home)
