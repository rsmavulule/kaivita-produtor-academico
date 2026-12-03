# 3. Arquitectura da solução

Fonte: `compose.yaml`, `backend/app/main.py`, `backend/app/db.py`, `frontend/middleware.ts`, `frontend/lib/session.ts` e as pastas `backend/app` e `frontend/app`, na tag `v1.0.0`.

## 3.1. Forma geral

Há um repositório e três processos. Não há microsserviços, fila nem cache externo.

```text
Browser
  │  HTML e cookie HttpOnly kaivita_session
  ▼
Next.js (web)          camada de apresentação e BFF
  │  fetch no servidor
  │  Authorization: Bearer <JWT> só nos pedidos privados
  ▼
FastAPI (api)          regras, autorização e persistência
  │  SQLAlchemy 2 síncrono
  ▼
PostgreSQL 16 (db)     tabelas, CHECK, chaves e Alembic
```

O browser não chama a API nos percursos autenticados. O comentário do Compose diz-o: os pedidos autenticados saem do servidor Next.js (`compose.yaml`, serviço `web`, variável `API_URL=http://api:8000`). A descoberta pública também é lida nesse servidor, sem cabeçalho de credenciais.

## 3.2. Camadas e módulos

| Camada | Responsabilidade | Módulos reais |
| --- | --- | --- |
| Apresentação | Páginas, formulários e middleware de rotas privadas | `frontend/app/**`, `frontend/components/**`, `frontend/middleware.ts` |
| BFF | Server Actions e funções de servidor que lêem o cookie, chamam a API e traduzem erros | `frontend/app/**/actions.ts`, `frontend/lib/actors.ts`, `products.ts`, `session.ts`, `public-offers.ts` |
| Aplicação HTTP | Routers, validação de entrada e códigos de resposta | `backend/app/main.py` e os `*_catalog.py`, `actors.py`, `auth.py`, `roles.py` |
| Domínio persistente | Entidades, transições e regras que não dependem do HTTP | `identity.py`, `products.py`, `offers.py`, `contacts.py`, `publication.py`, `authorization.py` |
| Persistência | Motor, sessão, commit antes da resposta, migrações | `db.py`, `backend/alembic/versions/0001`–`0008` |
| Infraestrutura | Três contentores, volume `pgdata`, saúde de cada serviço | `compose.yaml`; avaliação isolada em `compose.avaliacao.yaml` |

`main.py` regista, por esta ordem, autenticação, actores, produtos, ofertas, contactos, autorizações, ofertas públicas e o catálogo de papéis.

## 3.3. Percurso de um pedido autenticado

1. O browser pede, por exemplo, `/actores/{id}`.
2. `frontend/middleware.ts` só deixa passar `/inicio` e `/actores` se o cookie `kaivita_session` existir. A presença não prova que o token é válido. O comentário do ficheiro diz que a validade se confirma no servidor com `GET /auth/me`.
3. A página ou a Server Action corre no processo Next.js. `readSessionToken` lê o cookie (`frontend/lib/session.ts`). O JavaScript da página não lê esse cookie: está marcado `httpOnly` (`frontend/lib/cookie-policy.ts`).
4. O servidor Next envia o valor como Bearer para a API, no endereço interno `API_URL`.
5. A API valida assinatura, algoritmo HS256, emissor, expiração e o UUID em `sub` (`backend/app/tokens.py`).
6. Para um actor, `represented_actor` lê `user_actor_access`. Associação em falta, revogada ou de nível insuficiente levanta `ActorUnavailable`. O router responde 404 com «Actor não encontrado.» (`backend/app/actors.py`).
7. A regra de negócio corre na mesma sessão SQLAlchemy. Uma transição de oferta grava a oferta e uma linha em `offer_status_events`.
8. `CommitBeforeResponse` confirma a transacção antes de a linha de estado HTTP seguir para o cliente (`backend/app/db.py`). O gerador `get_session` ainda faz commit se a transacção continuar aberta, e faz rollback se houver excepção.
9. A API devolve JSON. O Next.js renderiza HTML.

Um pedido público salta os passos 2, 3 no que toca ao cookie e 6. `GET /public/offers` não exige sessão. A página `/ofertas/[offerId]`, quando a API responde 404, pode ela própria responder HTTP 200 com o texto «Oferta não encontrada.» Esse comportamento está registado no I8.4 e foi observado pelo estudante no CT-19, com o código 404 medido na API e não na página.

## 3.4. Separação de responsabilidades

- O papel comercial não autoriza a conta. A representação é que autoriza, e o papel `producer` é exigido à parte para produtos e ofertas.
- O produto não tem preço. A oferta não guarda a fotografia. O contacto não guarda a autorização. A autorização não guarda o valor do contacto.
- A disponibilidade (`available` ou `unavailable`) não é um estado do ciclo. O ciclo é `draft`, `published`, `suspended` e `withdrawn`.
- A criação de contas não passa pela API pública de registo. Passa pelo comando local.

## 3.5. Diagrama complementar

```mermaid
flowchart LR
  browser[Browser]
  web[Next.js BFF]
  api[FastAPI]
  db[(PostgreSQL)]
  browser -->|HTML e cookie| web
  web -->|Bearer só no privado| api
  web -->|sem credencial no público| api
  api -->|SQLAlchemy síncrono| db
```

## 3.6. O que a arquitectura não é

Não há segundo backend, gateway separado nem base de leitura. O BFF é o próprio servidor Next.js, não um processo adicional. O Compose de avaliação (`compose.avaliacao.yaml`) repete os três papéis noutro projecto, noutras portas e noutra base, para o I9 não escrever na base de desenvolvimento. Isso é isolamento de verificação, não uma segunda arquitectura.
