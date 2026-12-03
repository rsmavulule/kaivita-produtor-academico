# 4. Tecnologias e ferramentas

As versões abaixo são as declaradas nos ficheiros da tag `v1.0.0`. Este dossier não arrancou contentores nem executou `pip freeze` ou `npm ls`. Onde o lockfile repete a versão directa, isso fica dito. Não se apresentam vantagens medidas.

| Tecnologia | Versão identificada | Finalidade | Componente | Fonte | Natureza da versão |
| --- | --- | --- | --- | --- | --- |
| Python | imagem `python:3.13-slim` | Runtime da API | `backend/Dockerfile` | `FROM` | Tag de imagem. Sem digest nem patch confirmado em execução |
| FastAPI | `0.162.5` | API HTTP | `backend/app` | `backend/requirements.txt` | Pin `==`. Sem lock de hashes |
| Uvicorn | `0.54.0`, extra `standard` | Servidor ASGI | contentor `api` | `requirements.txt`; arranque em `backend/app/serve.py` | Pin `==` |
| SQLAlchemy | `2.1.8` | Mapeamento e sessão síncrona | `backend/app/db.py` e modelos | `requirements.txt` | Pin `==` |
| psycopg | `3.3.9`, extra `binary` | Driver PostgreSQL | URL `postgresql+psycopg://` | `requirements.txt`, `compose.yaml` | Pin `==` |
| Alembic | `1.20.1` | Migrações | `backend/alembic` | `requirements.txt`; `CMD` do Dockerfile aplica `upgrade head` | Pin `==` |
| Pydantic Settings | `2.16.2` | Configuração por ambiente | `backend/app/config.py` | `requirements.txt` | Pin `==`. A versão de Pydantic em si não está pinada neste ficheiro |
| argon2-cffi | `25.1.0` | Resumo Argon2id | `backend/app/passwords.py` | `requirements.txt` | Pin `==` |
| PyJWT | `2.15.1` | JWT HS256 | `backend/app/tokens.py` | `requirements.txt` | Pin `==` |
| pytest | `9.2.0` | Testes de backend | `backend/tests` | `backend/requirements-dev.txt` | Pin de desenvolvimento |
| httpx2 | `2.16.0` | Dependência declarada de teste | `requirements-dev.txt` | o mesmo ficheiro | Pin. Não foi confirmado o uso em cada teste |
| PostgreSQL | imagem `postgres:16-alpine` | Base relacional | serviço `db` | `compose.yaml` | Tag de imagem, não uma versão de patch executada neste dossier |
| Node.js | imagem `node:22-alpine` | Build e servidor da interface | `frontend/Dockerfile` | `FROM`; `npm ci` | Tag de imagem. O lockfile exige Node `>=20.9.0` para o Next |
| Next.js | `15.5.29` | Interface e BFF | `frontend/` | `frontend/package.json` e `package-lock.json` | Declarada e repetida no lock das dependências directas |
| React | `19.3.1` | Componentes | `frontend/` | `package.json` e lock | Igual |
| react-dom | `19.3.1` | Renderização | `frontend/` | `package.json` e lock | Igual |
| TypeScript | `5.9.3` | Tipos da interface | desenvolvimento | `package.json` | Dependência de desenvolvimento |
| Playwright | `1.65.1` | Testes de ponta a ponta | `frontend/e2e` | `package.json`, script `test:e2e` | Dependência de desenvolvimento |
| Docker Compose | ficheiro `compose.yaml`, nome `kaivita-produtor-academico` | Orquestração local | raiz | `compose.yaml` | A versão do binário Compose não está declarada no repositório |

Não há Redis, ORM de sessão, biblioteca de componentes nem cliente HTTP de terceiros no `package.json` do frontend. O servidor Next.js usa `fetch`.

O relatório I8.3 regista duas builds com Next.js 15.5.29, o que coincide com o pin. Esse relatório é evidência de execução naquela data, não uma nova medição deste dossier.
