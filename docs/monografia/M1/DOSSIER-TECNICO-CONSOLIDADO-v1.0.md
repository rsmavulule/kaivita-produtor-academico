# Dossier técnico consolidado — Kaivita Produtor Académico

Versão funcional: tag `v1.0.0`, commit `724338a82457cf04b939527127c250d279fd43e6`.
Parecer: aprovado com limitações.
Regularização posterior: commit `8d7deef75fd0da82f0bb5cc33767366be749102b`, apenas documental.

Este ficheiro reúne o conteúdo de `00-indice-dossier.md` a `12-matriz-fontes-tecnicas.md`. As afirmações técnicas citam o código e as evidências. Não são referências bibliográficas externas. O `README.md` da tag está atrás do código; prevalece a tag.


---

# Dossier técnico consolidado — M1.1

Kaivita Produtor Académico. Versão funcional congelada: tag `v1.0.0`, commit `724338a82457cf04b939527127c250d279fd43e6`. Parecer do I9: aprovado com limitações.

Este dossier reúne, para a redacção da monografia de Licenciatura em Desenvolvimento de Software da USTM — FCTI, a descrição do protótipo efectivamente implementado. Não é um incremento de desenvolvimento e não substitui a SRS v1.1.

## Delimitação das fontes

A descrição funcional corresponde ao código da tag `v1.0.0`. O commit posterior `8d7deef75fd0da82f0bb5cc33767366be749102b` altera apenas `docs/evidencias/I9/inventario-capturas.md` e espaços finais em `docs/evidencias/I9/casos-de-teste.md`. Não muda comportamento, testes, esquema nem resultados.

O `README.md` da mesma tag descreve um estado anterior, com Alembic `0006` e sem a interface pública dos contactos. A fonte do comportamento é o código e as evidências I8 e I9, não esse README.

As referências internas são caminhos do repositório, identificadores de requisitos e commits. Não são referências bibliográficas externas.

## Leitura

| Ficheiro | Conteúdo |
| --- | --- |
| `01-identificacao-e-escopo.md` | Finalidade, actores, incluído, excluído e versão |
| `02-processo-desenvolvimento.md` | Incrementos I0 a I9 e carácter do processo |
| `03-arquitectura.md` | Camadas, percurso do pedido e módulos |
| `04-tecnologias.md` | Versões declaradas e onde são usadas |
| `05-modelo-dados.md` | Entidades, restrições e migrações |
| `06-implementacao-funcional.md` | Dez mecanismos, com excertos curtos |
| `07-seguranca-privacidade-integridade.md` | Controlos implementados e limites |
| `08-reconciliacao-uml.md` | Diagramas face à implementação |
| `09-verificacao-e-testes.md` | Automatizada, manual e rastreabilidade |
| `10-resultados-e-limitacoes.md` | O que foi demonstrado e o que não foi |
| `11-evidencias-monografia.md` | Capturas elegíveis e lacunas |
| `12-matriz-fontes-tecnicas.md` | Onde confirmar cada afirmação |
| `DOSSIER-TECNICO-CONSOLIDADO-v1.0.md` | O mesmo conteúdo, num só documento |

## Como ler uma afirmação

- Comprovada: está no código da tag ou numa evidência de execução citada.
- Reportada: consta de um relatório de incremento e não foi reexecutada neste dossier.
- Inferência técnica: leitura do código, identificada como tal.
- Não confirmada: falta evidência. O texto diz o que falta, em vez de completar a lacuna.


---

# 1. Identificação e delimitação do protótipo

Fonte funcional: tag `v1.0.0`, commit `724338a82457cf04b939527127c250d279fd43e6`.

## 1.1. Finalidade

O Kaivita Produtor Académico é o protótipo construído de raiz para a monografia. Permite que uma conta autenticada represente um actor, pessoa ou organização, e que esse actor, quando tem o papel comercial de produtor e a representação de gestão, registe produtos e ofertas. Um visitante, sem sessão, pesquisa ofertas publicadas e consulta a ficha. O contacto comercial só aparece nessa ficha quando existe uma autorização vigente de divulgação.

O problema funcional tratado é o de publicar uma oferta agrícola com dono, estado e contacto controlados, e de a tornar consultável sem expor dados de actores que o visitante não deve ver. A SRS v1.1 é a especificação de referência (`docs/srs/Kaivita-produtor-SRSv1.1.docx`). Este dossier não a altera.

## 1.2. Actores e papéis

Há três noções que o código separa (`backend/app/identity.py`):

| Noção | Onde vive | Valores |
| --- | --- | --- |
| Conta | tabela `users` | email único, resumo da palavra-passe, estado `active` ou `disabled` |
| Actor | tabela `actors` | `person` ou `organization`; nome; localização geral; área de actuação; estado `active` ou `inactive` |
| Papel comercial | tabelas `roles` e `actor_roles` | `producer`, `buyer`, `partner` |
| Representação | tabela `user_actor_access` | nível `read` ou `manage`; estado `active` ou `revoked` |

Um actor pode acumular papéis. A conta não herda o papel: só actua através de uma representação activa. Criar produtos e ofertas exige representação `manage` e o papel `producer` no actor do caminho. A consulta privada admite `read` e `manage`. Quem não representa o actor recebe a mesma resposta de quem pede um actor inexistente: «Actor não encontrado.»

Não há registo público de contas. A criação de uma conta é um comando local, `backend/app/create_user.py`. O administrador da SRS não é um caso de uso da interface.

## 1.3. Funcionalidades implementadas

Na tag `v1.0.0` estão implementadas e expostas na API e na interface:

- Entrada com email e palavra-passe, sessão no cookie `kaivita_session` e término de sessão neste browser.
- Criação e actualização do perfil do actor, incluindo área de actuação distinta da localização geral.
- Associação e substituição dos papéis comerciais, sem duplicar o par actor/papel.
- Catálogo de produtos do actor: criar, editar e arquivar. A fotografia é uma referência HTTPS opcional, acompanhada de declaração do representante quando se pretende mostrá-la.
- Ofertas do actor: rascunho, publicação, actualização, suspensão, republicação a partir de suspensa e retirada definitiva.
- Pesquisa pública por texto, categoria e localização geral, e ficha pública da oferta elegível.
- Contactos comerciais privados, nos canais telefone, email e WhatsApp.
- Concessão e revogação da autorização de divulgação, com finalidade, versão do aviso e histórico.
- Apresentação pública só dos contactos com autorização vigente e contacto ainda coerente.
- Registo append-only das transições de estado da oferta.

As rotas privadas começam em `/inicio` e `/actores`. A descoberta pública está em `/`, `/ofertas` e `/ofertas/[offerId]`.

## 1.4. Funcionalidades deliberadamente fora do protótipo

Não estão implementadas, e não devem ser descritas como existentes:

- Registo público, recuperação de palavra-passe e renovação de token.
- Concessão de representação a outras contas pela interface.
- Fluxo comercial próprio do comprador ou do parceiro. O papel pode ser associado; a SRS adia o fluxo.
- Encomendas, pagamentos, cálculo de frete, filas, Redis, sincronização offline e inteligência artificial.
- Armazenamento do ficheiro da fotografia. Guarda-se o URL.
- Mapa, coordenadas e CRUD de delegações.
- Backoffice e implantação em produção.
- Apagamento físico dos registos de negócio. Arquivar, desactivar, revogar e retirar conservam a linha. As chaves estrangeiras usam `ON DELETE RESTRICT`.

## 1.5. Protótipo académico e solução comercial

Este repositório é independente. Não contém código do projecto comercial da Kaivita Labs, e este dossier não o consultou. A versão `v1.0.0` é o congelamento académico aceite para demonstração, com as limitações do capítulo 10. Não é uma versão comercial pronta para produção: o Compose local não termina TLS, não houve implantação pública e não houve avaliação com produtores ou compradores.

## 1.6. Identificação da versão definitiva

| Elemento | Valor | Fonte |
| --- | --- | --- |
| Tag funcional | `v1.0.0` | Git, objecto da tag no commit seguinte |
| Commit funcional | `724338a82457cf04b939527127c250d279fd43e6` | `git rev-parse v1.0.0` |
| Mensagem | `docs(i9): consolidate student verification and academic acceptance` | `git log -1` |
| Candidato anterior | `v1.0.0-rc.1` em `87cc24f` | histórico Git |
| Esquema | Alembic `0008_offer_status_events` | `backend/alembic/versions/0008_offer_status_events.py` |
| Parecer | Aprovado com limitações | `docs/evidencias/I9/parecer-aceitacao.md` |
| Correcção posterior | `8d7deef`, só documentação do I9 | `git diff --stat v1.0.0 HEAD` |


---

# 2. Processo de desenvolvimento

Fonte: histórico Git de `e0901a8` até `724338a`, mais os relatórios em `docs/evidencias/`. O commit `8d7deef` é posterior à tag e só documental.

## 2.1. O que o histórico mostra

O repositório foi construído por incrementos numerados, cada um com um objectivo fechado e, na maior parte dos casos, um commit `feat` ou `fix`. Há ciclos em que um incremento implementa e um incremento seguinte corrige testes ou reconcilia a especificação. Isso é desenvolvimento incremental e iterativo, observado nos commits e nos relatórios.

Não há, nestes documentos, evidência de que se tenha aplicado integralmente Scrum, XP ou RUP: não há sprints, quadro de tarefas, programação em pares nem fases RUP registadas. Não se deve afirmar essa aplicação.

## 2.2. Incrementos

| Incremento | Commit | Objectivo observado | Resultado e evidência |
| --- | --- | --- | --- |
| I0 | `3020586`, `3d5471d` | Fundação: Compose com PostgreSQL, FastAPI e Next.js, migração vazia | Três serviços e Alembic `0001_initial`. Mensagem do segundo commit: correcção do Compose e evidências de teste |
| I1.1 | `e01bb17` | Persistência de identidade e acesso | Tabelas `users`, `actors`, `roles`, `actor_roles`, `user_actor_access`. Migração `0002_identity_access` |
| I1.2 | `dc2411b` | Autenticação | Argon2id, JWT HS256, `POST /auth/login` e `GET /auth/me`. `backend/app/passwords.py`, `tokens.py`, `auth.py` |
| I1.3 | `28d150a` | Autorização de representação | `read` e `manage` lidos na base a cada pedido. `backend/app/authorization.py` |
| Correcção | `9ec09a3` | Caminho do `.env` na raiz e OpenAPI com Bearer | Não acrescenta funcionalidade de negócio |
| I2 | `0f08356` | Actores e papéis comerciais | API de criação, consulta, actualização e substituição de papéis. `actors.py`, `actor_roles.py` |
| I3 | `c8b82e5` | Catálogo de produtos do actor | Migração `0003_products`. Produto sem preço |
| I4 | `bd6b884` | Ofertas comerciais do actor | Migração `0004_offers`. Ciclo rascunho, publicada, suspensa, retirada |
| I5.1 | `a53f484` | Sessão na interface | Cookie HttpOnly. O browser não recebe o JWT para chamar a API |
| I5.2 | `7503d7e` | Interface de actores e papéis | Rotas `/actores` |
| I5.3 | `d8e3a80` | Interface de produtos | Rotas `.../produtos` |
| I5.4 | `c36fd3f` | Interface de ofertas | Rotas `.../ofertas` |
| I5.5 | `4d049b1` | Consistência transaccional e testes de ponta a ponta | Commit antes da resposta HTTP. `backend/app/db.py`, classe `CommitBeforeResponse` |
| I6.1 | `3e8316f` | Descoberta pública na API | `GET /public/offers`. `public_offers.py`, `public_catalog.py` |
| I6.2 | `02e4ff4` | Interface pública | `/`, `/ofertas`, `/ofertas/[offerId]` |
| I7.1 | `ae9912b` | Contactos privados | Migração `0005_contacts`. Nascem com visibilidade privada |
| I7.2 | `b2edc72` | Autorização de divulgação | Migração `0006_publication_authorizations`. Histórico sem cópia do valor |
| I7.3 | `045a634` | Interface de contactos e da divulgação pública | Páginas privadas de contactos e leitura pública na ficha |
| I8.0 | `d8338ac` | Reconciliação documental com a SRS v1.1 | Matrizes e lacunas. Sem funcionalidade nova. `docs/evidencias/I8.0/` |
| I8.1 | `1a119b5` | Área de actuação e direitos da fotografia | Migração `0007_coverage_and_image_rights` |
| I8.2 | `d3fb83d` | Auditoria das transições e salvaguardas de privacidade | Migração `0008_offer_status_events`. Log de acesso sem query string |
| I8.3 | `ba62f25` | Estabilização dos testes de ponta a ponta | Nenhuma alteração de produção, segundo `docs/evidencias/I8.3/relatorio-final.md`. Duas suites de 280 e duas de 68 |
| I8.4 | `87cc24f` | Candidato isolado de avaliação | Tag `v1.0.0-rc.1`. Ambiente `kaivita-avaliacao`, sem repor a base de desenvolvimento. `docs/evidencias/I8.4/` |
| I9 | `724338a` | Verificação manual do estudante e aceitação | 30 casos aprovados. Tag `v1.0.0`. `docs/evidencias/I9/` |
| Pós-tag | `8d7deef` | Inventário do arquivo local e espaços finais | Não entra na versão funcional |

## 2.3. Decisões que se repetem no processo

- Uma funcionalidade entra primeiro na API e na migração, e a interface segue no incremento seguinte. Acontece em actores, produtos, ofertas, descoberta e contactos.
- O que a SRS pedia e o diagrama não mostrava foi fechado no código no I8.1 e no I8.2, sem editar os diagramas. A reconciliação ficou escrita.
- Os testes de ponta a ponta falhados no I8.2 foram tratados no I8.3 como sincronização dos testes, sem mudança de produção. Essa classificação é a do relatório I8.3. Este dossier não reexecutou as suites.
- A avaliação com pessoas ficou para o I9 e foi executada pelo estudante, não pelos entrevistados da fase exploratória.

## 2.4. Características incrementais e iterativas

Incremental: cada commit acrescenta um bloco identificável, da fundação até à aceitação, e as migrações `0001` a `0008` não reescrevem as anteriores.

Iterativo: o I5.5 volta à transacção depois de a interface existir; o I8.0 volta à SRS depois da implementação; o I8.1 e o I8.2 fecham lacunas encontradas nessa leitura; o I8.3 repete as suites até duas execuções consecutivas sem falhas; o I9 volta ao mesmo candidato com casos manuais e o parecer regista limitações em vez de as tratar como defeitos novos.


---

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


---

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


---

# 5. Modelo de dados

O diagrama `docs/srs/diagramas/02-classes.drawio` é o modelo conceptual. As tabelas abaixo são o modelo relacional da tag `v1.0.0`, cabeça Alembic `0008_offer_status_events`. As chaves primárias são UUID, com omissão `gen_random_uuid()`, salvo as chaves compostas indicadas.

## 5.1. Utilizadores — `users`

Responsabilidade: conta autenticável. O email é o login. Não há coluna `login` separada; o diagrama conceptual chama-lhe `login`.

Atributos: `id`, `email`, `password_hash`, `status` (`active`, `disabled`).

Chave primária: `id`. Chaves estrangeiras: nenhuma de saída. Cardinalidade: uma conta tem zero ou mais representações.

Restrições: `uq_users_email`; `ck_users_email` (minúsculas, um `@`, sem espaço, até 320); `ck_users_password_hash` (resumo não vazio); `ck_users_status`.

Regra: não há registo público. Conta `disabled` não deve autenticar. O resumo é Argon2id e não é reversível neste código.

## 5.2. Actores — `actors`

Responsabilidade: pessoa ou organização. O papel comercial não fica nesta tabela.

Atributos: `id`, `kind` (`person`, `organization`), `display_name`, `general_location` anulável, `coverage_area` anulável, `status` (`active`, `inactive`).

Chave primária: `id`.

Restrições: nome e, quando preenchidos, localização e área sem ficar só com espaços; `kind` e `status` fechados. `coverage_area` entrou na migração `0007` e não está no diagrama de classes.

Regras: RF-01. A área de actuação é independente da localização geral. Não há mapa nem delegações.

## 5.3. Papéis comerciais — `roles` e `actor_roles`

`roles` é um catálogo fechado semeado com três UUID estáveis: `producer`, `buyer`, `partner` (`COMMERCIAL_ROLE_IDS` em `identity.py`). Chave `id`. Unicidade de `code`.

`actor_roles` é a associação N:M. Chave primária composta `(actor_id, role_id)`, que impede o par repetido (RB-01). Chaves estrangeiras para `actors` e `roles`, `ON DELETE RESTRICT`.

Cardinalidade: um actor tem zero ou mais papéis; um papel está em zero ou mais actores. A API do I2 recusa uma lista vazia na substituição. A tabela, por si, aceita um actor sem linhas. O papel `producer` é exigido pela API para produtos e ofertas; a base não tem um `CHECK` desse papel. Essa fronteira está escrita no próprio módulo.

## 5.4. Representações — `user_actor_access`

Responsabilidade: autorizar uma conta a representar um actor. Não é um papel comercial.

Atributos: `user_id`, `actor_id`, `access_level` (`read`, `manage`), `status` (`active`, `revoked`).

Chave primária: `(user_id, actor_id)`. Chaves estrangeiras para `users` e `actors`, `ON DELETE RESTRICT`.

Cardinalidade: uma conta representa zero ou mais actores; um actor tem zero ou mais representantes; cada par existe uma vez.

Regra: RB-10. Só `manage` activo altera. `read` activo consulta. Revogar conserva a linha.

## 5.5. Produtos — `products`

Responsabilidade: catálogo do actor. Não tem preço, quantidade nem entrega.

Atributos: `id`, `owner_actor_id`, `name`, `description`, `category`, `image_ref` anulável, `status` (`active`, `archived`), `image_rights_ref`, `image_rights_declared_at`, `image_rights_declared_by`.

Chave primária: `id`. Chave estrangeira do dono para `actors`, e da conta declarante para `users`. Unicidade `(id, owner_actor_id)` para a oferta poder referir o par.

Restrição `ck_products_image_rights`: ou os três campos da declaração são nulos, ou estão preenchidos, há `image_ref` e esse valor é igual a `image_rights_ref`.

Regras: RB-02 e RB-08. A categoria é texto livre, não uma tabela. Arquivar muda o estado e mantém a linha. A declaração é a afirmação do representante, não uma verificação da licença.

## 5.6. Ofertas — `offers`

Responsabilidade: condições comerciais de um produto do mesmo actor.

Atributos: `id`, `product_id`, `owner_actor_id`, `price`, `currency`, `quantity`, `unit`, `availability` (`available`, `unavailable`), `delivery_terms`, `status` (`draft`, `published`, `suspended`, `withdrawn`). Preço, moeda, quantidade, unidade, disponibilidade e condições podem ser nulos no rascunho.

Chave primária: `id`. Chave estrangeira do dono para `actors`. Chave estrangeira composta `(product_id, owner_actor_id)` para `products (id, owner_actor_id)`, `ON DELETE RESTRICT` e `ON UPDATE RESTRICT`. Assim a oferta não aponta para um produto de outro actor.

Restrições: preço e quantidade não negativos; moeda em três letras maiúsculas; quantidade zero com disponibilidade `available` recusada; oferta `published` só com preço, moeda, quantidade, unidade e disponibilidade válidos (`ck_offers_published`).

Regras: RB-04, RB-05, RB-06 e RB-09. As condições de entrega são texto informativo, sem frete. A retirada é terminal. A republicação é a transição `suspended` para `published`, com as mesmas exigências de uma publicação.

## 5.7. Eventos de transição — `offer_status_events`

Responsabilidade: rasto append-only de uma mudança efectiva de estado. Não copia preço, quantidade, textos nem contactos. Não está no diagrama de classes. O diagrama de estados mostra as transições, não esta tabela.

Atributos: `id`, `offer_id`, `previous_status`, `new_status`, `performed_by_user_id`, `occurred_at`.

Chaves estrangeiras para `offers` e `users`, `ON DELETE RESTRICT`.

`ck_offer_status_events_transition` admite só: rascunho para publicada; suspensa para publicada; publicada para suspensa; e rascunho, publicada ou suspensa para retirada. A criação do rascunho não gera evento. Uma transição inválida não cabe nesta restrição.

Regra associada: RNF-07, no sentido de rasto da transição, como classificado no I8.4.

## 5.8. Contactos — `public_contacts`

O nome da tabela é histórico. O contacto nasce privado.

Atributos: `id`, `actor_id`, `channel` (`phone`, `email`, `whatsapp`), `value`, `visibility` (`private`, `public`), `status` (`active`, `inactive`), `revision` a partir de 1, `created_at`, `updated_at`.

Chave primária: `id`. Chave estrangeira para `actors`. Unicidade `(id, actor_id)` para a autorização composta. Índice único parcial de `(actor_id, channel, value)` onde `status = active`.

Restrições: valor com 1 a 320 caracteres já aparado; contacto inactivo não pode ficar `public`; revisão pelo menos 1.

Regras: o valor canónico de telefone e WhatsApp fica com `+` e 8 a 15 algarismos, sem inferir indicativo. O email comercial não reutiliza a normalização da conta, porque a parte local conserva a forma introduzida. Alterar canal ou valor incrementa `revision`. Desactivar não incrementa a revisão e não apaga a linha.

## 5.9. Autorizações — `publication_authorizations`

Responsabilidade: histórico de divulgação de um contacto. Não guarda o valor.

Atributos: `id`, `actor_id`, `contact_id`, `contact_revision`, `channel`, `purpose` (só `commercial_discovery`), `notice_version`, `granted_by_user_id`, `granted_at`, `revoked_by_user_id`, `revoked_at`, `revocation_reason` (`manual`, `contact_changed`, `contact_deactivated`).

Chave primária: `id`. Chave estrangeira composta `(contact_id, actor_id)` para `public_contacts`. Operadores com chave para `users`.

Índice único parcial `uq_publication_authorizations_current` em `contact_id` onde `revoked_at` é nulo: no máximo uma autorização vigente por contacto. A revogação exige instante, operador e motivo, com `revoked_at >= granted_at`.

O diagrama conceptual tem uma autorização e uma chave única a partir do contacto. A tabela implementada guarda o histórico. A chave única conceptual não conservaria a revogação. A divergência está justificada em `docs/evidencias/I8.4/reconciliacao-uml.md`.

A divulgação pública exige autorização vigente, revisão e canal iguais aos do contacto actual, contacto activo e visibilidade coerente. Mudar ou desactivar o contacto revoga a autorização vigente.

## 5.10. Evolução das migrações

| Revisão | Parte de | O que cria ou altera |
| --- | --- | --- |
| `0001_initial` | nenhuma | Não cria tabelas de negócio. Fixa `alembic_version` |
| `0002_identity_access` | `0001` | Contas, actores, papéis, associação e representação. Semeia os três papéis |
| `0003_products` | `0002` | `products` |
| `0004_offers` | `0003` | `offers` e a chave composta com o dono do produto |
| `0005_contacts` | `0004` | `public_contacts` |
| `0006_publication_authorizations` | `0005` | Histórico de autorizações e o índice da vigente |
| `0007_coverage_and_image_rights` | `0006` | `actors.coverage_area` e as colunas da declaração de direitos |
| `0008_offer_status_events` | `0007` | `offer_status_events` e o `CHECK` das transições |

O contentor da API executa `alembic upgrade head` antes de aceitar pedidos (`backend/Dockerfile`). Não houve migração depois de `0008` na tag `v1.0.0`.


---

# 6. Implementação funcional

Cada mecanismo está no código da tag `v1.0.0`. Os excertos são curtos e não substituem o ficheiro. A verificação citada é a registada no I8.3 e no I9; as suites não foram repetidas para este dossier.

## 6.1. Autenticação e sessão

Finalidade: identificar a conta e manter a sessão neste browser.

Fluxo: `POST /auth/login` recebe email e palavra-passe. A API compara o resumo Argon2id. Se a conta não existir, verifica um resumo fictício para aproximar o tempo, e a resposta pública não distingue o motivo. O JWT leva `sub`, `iat`, `exp` e `iss`. O servidor Next.js grava-o no cookie `kaivita_session`, com `httpOnly`, `sameSite=lax` e `secure` conforme o protocolo observado. Terminar a sessão grava o cookie vazio. A interface fica em `/login?motivo=terminada`.

Regras: palavra-passe entre 8 e 128 caracteres; token HS256; emissor configurado; expiração por omissão de 1800 segundos no Compose. O JWT não leva email nem permissões.

Componentes: `backend/app/auth.py`, `passwords.py`, `tokens.py`; `frontend/app/login/`, `frontend/lib/session.ts`, `frontend/middleware.ts`.

Evidência: testes `backend/tests/test_auth.py` e `frontend/e2e/auth.spec.ts`, no conjunto das 280 e 68. Casos manuais CT-01, CT-02 e CT-03 aprovados. O término de sessão é o CT-28, aprovado no texto do estudante; a captura não é elegível para publicação porque o campo da palavra-passe está preenchido.

```python
# backend/app/tokens.py — o token não transporta permissões
payload = {
    "sub": str(user_id),
    "iat": issued_at,
    "exp": issued_at + timedelta(seconds=lifetime),
    "iss": settings.jwt_issuer,
}
```

Limite: apagar o cookie não revoga o JWT. Até expirar, um cliente que ainda tenha o token pode apresentá-lo à API.

## 6.2. Representação e controlo de acesso

Finalidade: a conta só vê e altera actores que representa.

Fluxo: cada pedido privado relê `user_actor_access`. `read` e `manage` activos consultam. Só `manage` altera. A lista de actores devolve apenas os pares activos da conta.

Regras: falta de representação, representação revogada e actor inexistente produzem o mesmo 404, «Actor não encontrado.» Não há página intitulada acesso negado.

Ficheiros: `backend/app/authorization.py`, `actors.py`. Interface: `/actores`.

Evidência: `backend/tests/test_authorization.py`; CT-07 e CT-08 aprovados. As capturas desses casos ficam só em arquivo local, por mostrarem a barra de favoritos. A evidência publicável do representante é CT-03-01.png e CT-04-01.png.

## 6.3. Papéis comerciais

Finalidade: associar `producer`, `buyer` e `partner` ao actor, sem duplicar o par.

Fluxo: `GET /roles` lista o catálogo. `PUT /actors/{id}/roles` substitui o conjunto. A chave primária de `actor_roles` impede a repetição.

Regras: a lista vazia é recusada pela API. Ter o papel de produtor não substitui a representação `manage`. O comprador não tem fluxo de compra.

Ficheiros: `backend/app/actor_roles.py`, `roles.py`, `identity.py`. Interface: ficha do actor.

Evidência: `backend/tests/test_actor_roles.py`; CT-06 aprovado; CT-06-02.png mostra Produtor e Comprador no mesmo actor.

## 6.4. Produtos

Finalidade: catálogo do actor produtor.

Fluxo: criar, listar, ler, actualizar e `POST .../archive`. O dono vem do caminho, não do corpo. Arquivar muda `status` para `archived`.

Regras: nome, descrição e categoria obrigatórios. Sem papel `producer`, a API recusa. Outro actor não alcança o produto: a consulta filtra por `owner_actor_id`.

Endpoints: `POST|GET /actors/{actor_id}/products`, `GET|PATCH /actors/{actor_id}/products/{product_id}`, `POST .../archive`.

Ficheiros: `backend/app/products.py`, `catalog.py`; `frontend/app/(privada)/actores/[actorId]/produtos/`.

Evidência: `backend/tests/test_products.py`, `frontend/e2e/products.spec.ts`; CT-09 e CT-10. CT-09-01.png mostra a Cebola activa sem referência.

## 6.5. Ciclo de vida das ofertas

Finalidade: rascunho incompleto, publicação só quando a oferta está completa, suspensão, republicação e retirada.

Fluxo: criar pode deixar preço e quantidade por preencher. Publicar exige preço, moeda, quantidade, unidade e disponibilidade válidos. Suspender passa de `published` a `suspended`. Publicar de novo, a partir de `suspended`, revalida. Retirar, a partir de rascunho, publicada ou suspensa, termina em `withdrawn`. Não há `DELETE` nem transição de saída da retirada.

A republicação não tem endpoint próprio. É `POST .../publish` quando o estado actual é `suspended`.

Ficheiros: `backend/app/offers.py`, `offer_catalog.py`; páginas `.../ofertas`.

Evidência: `test_lifecycle_follows_the_approved_state_diagram` em `backend/tests/test_offers.py`; CT-12 a CT-15, CT-24, CT-25 e CT-27, todos aprovados. Capturas elegíveis: CT-12-01, CT-13-01, CT-13-02, CT-14-01, CT-15-02, CT-24-01, CT-25-01, CT-27-03.

```python
# backend/app/offers.py — publicação incompleta não passa o CHECK
# ck_offers_published exige, no estado published, preço, moeda,
# quantidade, unidade e disponibilidade, e recusa quantidade zero disponível.
```

A frase do estudante no CT-13 inclui «Preço inválido.» e «Quantidade zero não pode estar disponível.» As capturas mostram o rascunho, os valores inválidos e o alerta de publicação; as duas frases não estão legíveis no enquadramento. A classificação mantém-se a do estudante.

## 6.6. Pesquisa e descoberta pública

Finalidade: o visitante consulta ofertas elegíveis sem sessão.

Fluxo: `GET /public/offers` filtra texto, categoria e localização geral, com página. A ficha `GET /public/offers/{id}` devolve a oferta publicada cujo produto permite a consulta. Rascunho, suspensa e retirada não entram. Oferta de produto arquivado pode permanecer publicada, com aviso, até ser suspensa ou retirada; o selector de nova oferta deixa de oferecer esse produto.

Ficheiros: `backend/app/public_offers.py`, `public_catalog.py`; `frontend/app/(descoberta)/`.

Evidência: `backend/tests/test_public_offers.py`, `frontend/e2e/public-offers.spec.ts`; CT-16 a CT-19 e CT-24-02. A pesquisa com resultados e as fichas públicas mostram a fotografia da cebola ou do tomate, cuja licença específica não está confirmada. Essas capturas não são elegíveis. A captura elegível da pesquisa é CT-24-02.png, com zero ofertas. A ficha «Oferta não encontrada.» está em CT-19-02.png, também fora do Git, por causa da barra de favoritos. A lacuna de figura está no capítulo 11.

## 6.7. Contactos comerciais

Finalidade: guardar telefone, email ou WhatsApp do actor, em privado.

Fluxo: criar, listar, ler, corrigir e desactivar. O valor é normalizado. Um contacto activo não repete canal e valor no mesmo actor. O inactivo não se corrige.

Endpoints: `/actors/{actor_id}/contacts`.

Ficheiros: `backend/app/contacts.py`, `contact_catalog.py`; páginas `.../contactos`.

Evidência: `backend/tests/test_contacts.py`; CT-20 aprovado; CT-20-01.png mostra o WhatsApp sintético activo, privado e sem autorização vigente.

## 6.8. Autorização e revogação da divulgação

Finalidade: o contacto só sai na ficha pública com autorização vigente e coerente.

Fluxo: a concessão exige confirmação, finalidade `commercial_discovery` e uma versão de aviso suportada. Grava uma linha de histórico e passa a visibilidade a `public`. A revogação manual preenche operador, instante e motivo `manual`, e o contacto deixa de ser projectado. Alterar ou desactivar o contacto revoga a vigente com o motivo correspondente. Uma repetição da mesma concessão vigente é idempotente.

Endpoints: por baixo de `/actors/{actor_id}/contacts`, colecção de autorizações, concessão e revogação (`publication_catalog.py`). Leitura pública: `GET /public/offers/{offer_id}/contacts`.

Ficheiros: `backend/app/publication.py`, `publication_catalog.py`, `public_catalog.py`.

Evidência: `backend/tests/test_publication.py`, incluindo a ocultação antes de a resposta terminar; `frontend/e2e/contacts.spec.ts`; CT-21, CT-22 e CT-23. Capturas elegíveis: CT-21-01.png (estado activo, visibilidade pública, revisão 1), CT-22-01.png (revogada, finalidade, aviso v1, motivo manual) e CT-23-01.png (motivo alteração do contacto). As fichas públicas com o número e a fotografia não são elegíveis.

## 6.9. Declaração de direitos da fotografia

Finalidade: não projectar uma referência HTTPS sem a afirmação do representante sobre essa referência exacta.

Fluxo: a referência tem de ser HTTPS, sem credenciais, sem espaços e sem anfitrião local, até 2048 caracteres. A função `is_public_image_ref` não resolve o DNS nem descarrega o ficheiro. A declaração grava a referência, o instante e a conta. Se a referência mudar, a declaração deixa de coincidir e a projecção pública omite a imagem. Sem referência, o produto continua válido.

Ficheiros: `backend/app/products.py`; formulários em `frontend/app/(privada)/actores/[actorId]/produtos/`.

Evidência: `backend/tests/test_i81_coverage_image.py`; CT-11 aprovado. CT-11-01.png, elegível, mostra a recusa de um endereço que não é HTTPS. CT-11-02.png mostra a fotografia e fica de fora. A referência gravada nessa execução, lida na captura durante o I9.3, é uma página da Vecteezy, não o Unsplash indicado pelo estudante. A declaração da aplicação e a licença do ficheiro são coisas diferentes.

## 6.10. Eventos de transição das ofertas

Finalidade: conservar quem mudou o estado, de que estado para qual, e quando, sem copiar o conteúdo comercial.

Fluxo: publicar, suspender e retirar gravam `offer_status_events` na mesma transacção da mudança. O operador é a conta do token. O instante é o da gravação. Não há endpoint público deste rasto no conjunto de routers visto em `main.py`; a tabela é de auditoria interna.

Ficheiros: `backend/app/offers.py`, migração `0008_offer_status_events.py`, testes `backend/tests/test_i82_offer_events.py`.

Evidência automatizada: esses testes entram nas 280. Evidência manual: CT-30-01.png mostra, depois do reinício, `events=9` e Alembic `0008_offer_status_events`. A captura não lista os nove eventos um a um. Não se inventa o conteúdo de cada linha.


---

# 7. Segurança, privacidade e integridade

O protótipo implementa os controlos abaixo. Não é um sistema certificado, não foi sujeito a auditoria de segurança externa e não foi avaliada a conformidade com legislação de protecção de dados. Q-06, sobre prazos legais, permanece parcialmente aberta e fora dos 27 requisitos.

| Mecanismo | Implementação | Limite conhecido |
| --- | --- | --- |
| Palavra-passe | Argon2id, `time_cost=3`, `memory_cost=65536`, `parallelism=4`, `hash_len=32`, `salt_len=16` (`passwords.py`). Texto simples só em memória no login ou na criação. Conta inexistente verifica um resumo fictício | Não há recuperação nem rotação. O mínimo é 8 caracteres |
| JWT | HS256, claims `sub`, `iat`, `exp`, `iss`. Segredo obrigatório, sem omissão (`compose.yaml`) | Terminar a sessão não revoga o token. Não há lista de tokens activos |
| Cookie | `kaivita_session`, `httpOnly`, `sameSite=lax`, `path=/`. `Secure` segue o protocolo observado pelo Next.js, não o `x-forwarded-proto` cru | Em HTTP local, `Secure` fica desligado. O Compose de desenvolvimento não usa TLS |
| Autorização | Cada pedido relê `user_actor_access`. O JWT não traz permissões (`authorization.py`) | Corrida residual: uma escrita já iniciada pode coincidir com a revogação noutro pedido. Nas transições de oferta, desde o I8.2, há bloqueio da linha e releitura. O caso geral da representação não ficou eliminado (`docs/evidencias/I8.4/limitacoes-finais.md`) |
| Papel e permissão | Papel comercial em `actor_roles`. Permissão de representação em `user_actor_access` | O papel `producer` é regra da API, não um `CHECK` da base |
| Isolamento | Lista filtrada pela conta. Recurso alheio ou inexistente: 404 opaco | A interface do comprador ainda mostra o formulário Novo actor. A conta não fica globalmente impedida de criar actores. Não acede aos que não representa |
| Validação | Pydantic nos corpos; normalização de email, telefone e URL; CHECK na base | Texto livre não é filtrado quanto a dados pessoais |
| Integridade referencial | Chaves estrangeiras `ON DELETE RESTRICT`. Oferta ligada ao par produto/dono | Não há apagamento em cascata. Também não há comando de apagar na API de negócio |
| Transacções | `CommitBeforeResponse` confirma antes da resposta. Excepção faz rollback (`db.py`) | O desenho responde à leitura imediata pela interface. Não é um teste de falha do disco |
| Concorrência | Índice único da autorização vigente. `CHECK` das transições. Bloqueio na transição da oferta, segundo o I8.2 | A corrida de revogação de acesso permanece como limite |
| Minimização pública | A ficha pública não leva email da conta, resumo, identificador de quem declarou direitos nem valor de contacto sem autorização | Nome, localização, área, descrição e URL podem ser escritos pelo utilizador e ficar públicos. A aplicação avisa e não detecta dados pessoais dentro do texto ou da imagem |
| Divulgação | Finalidade única, aviso com versão, confirmação explícita, no máximo uma autorização vigente | Uma autorização cobre um contacto de cada vez |
| Revogação | Manual, por alteração ou por desactivação. A projecção seguinte omite o contacto | Uma página já aberta no browser só muda na consulta seguinte |
| Auditoria | `offer_status_events` e o histórico de autorizações, sem o valor do contacto | Não há trilha de todas as alterações de perfil ou de preço |
| Logs | O access log conserva método, estado e segmentos conhecidos ou UUID. Query string e segmentos livres saem como `{omitido}` (`access_log.py`). Falha de ligação regista o tipo da excepção, não a URL | Não se afirma que todos os outros logs da stack foram revistos um a um neste dossier |

O isolamento entre a base de desenvolvimento e a base de avaliação é operacional: projecto Compose `kaivita-avaliacao`, volume próprio, portas 5436, 8020 e 3020, emissor JWT distinto. Está em `compose.avaliacao.yaml` e em `docs/evidencias/I8.4/ambiente-avaliacao.md`. Não substitui um controlo de segurança dentro da aplicação.


---

# 8. Reconciliação dos diagramas UML

Os diagramas não foram modificados. Estão em `docs/srs/diagramas/`, com exportações SVG na pasta `svg/`. A comparação usa o código da tag `v1.0.0` e a leitura já registada em `docs/evidencias/I8.4/reconciliacao-uml.md`. As células abaixo que citam um rótulo foram confirmadas no XML do `.drawio` durante este dossier.

Prioridade para a monografia: alta, se o texto ou a figura induzirem o leitor a um comportamento que o protótipo não tem; média, se a figura estiver incompleta mas a SRS e o código coincidirem; baixa, se for um rótulo impreciso sem efeito na leitura funcional.

| Diagrama | Elemento | Implementação | Correspondência | Divergência | Correcção recomendada | Prioridade |
| --- | --- | --- | --- | --- | --- | --- |
| `01A-contexto-negocio.drawio` | Contexto de negócio do protótipo | O sistema implementado é o protótipo de publicação e consulta, não a solução comercial | Correspondência de âmbito, no nível do I8.4 | Não foi reextraído cada actor externo neste dossier | Usar a figura como contexto e remeter o detalhe ao diagrama 01B | Baixa |
| `01B-casos-de-uso-sistema.drawio` | UC-01 a UC-08, com os nomes do ficheiro | Os oito casos estão implementados e constam como validados em `docs/evidencias/I8.4/matriz-casos-de-uso-final.md` | Correspondem | «Validar dados e propriedade da oferta» e «Aplicar filtros de pesquisa» são comportamentos internos, não casos numerados | Mantê-los como inclusão, como a nota do I8.4 | Baixa |
| `01B-casos-de-uso-sistema.drawio` | Actor Administrador | Não há caso de uso de administração na interface. A conta cria-se por `backend/app/create_user.py` | Parcial | O administrador aparece desenhado | Dizer, na legenda, que é operação local e não caso de uso do protótipo | Média |
| `02-classes.drawio` | `Actor` com `generalLocation`, sem área de actuação | Coluna `actors.coverage_area`, migração `0007` | Divergente | `coverage_area` existe no código e na SRS (RF-01) e falta no diagrama | Acrescentar `coverageArea`, distinto de `generalLocation` | Alta |
| `02-classes.drawio` | `Product.imageRef` | `image_ref` mais `image_rights_ref`, instante e conta declarante, com `ck_products_image_rights` | Incompleto | A declaração de direitos não está desenhada | Acrescentar a declaração ou uma nota: a referência só é pública se a declaração for da mesma referência | Alta |
| `02-classes.drawio` | `Offer` e `OfferStatus` | Tabela `offers` com os mesmos atributos comerciais e os quatro estados | Correspondem | Nenhuma nos atributos lidos | Nenhuma | — |
| `02-classes.drawio` | Ausência de rasto de transição | Tabela `offer_status_events` | Divergente | O diagrama de classes não tem `OfferStatusEvent` | Acrescentar a classe como rasto, sem preço, texto ou contacto | Alta |
| `02-classes.drawio` | `PublicationAuthorization` e chave a partir de `PublicContact` | Tabela de histórico, sem o valor do contacto, índice único parcial da vigente | Divergente de forma justificada | Uma chave única não conserva revogações | Manter o histórico na legenda, em vez de desenhar uma só FK vigente | Alta |
| `02-classes.drawio` | `User.login` | Coluna `users.email` | Correspondem no papel | O nome do atributo difere. A SRS admite email/login | Dizer que o login implementado é o email | Baixa |
| `04-componentes.drawio` | Aplicação Web Next.js, API REST FastAPI, Persistência PostgreSQL, Migrações Alembic | Os três processos e o Alembic do contentor `api` | Correspondem | A nota do diagrama diz, correctamente, que o Compose não é componente de negócio | Nenhuma na estrutura | — |
| `04-componentes.drawio` | Conector com o rótulo `DLL / Migrações` | Não há DLL. As migrações são Alembic em Python | Divergente | O rótulo não descreve a implementação | Substituir o rótulo por SQL ou por Alembic | Média |
| `04-componentes.drawio` | Conector `HTML / JSON` | O browser recebe HTML. O Next.js fala JSON com a API, no servidor | Simplificação aceitável | O desenho não mostra o BFF | Uma nota de que o JWT não sai para o JavaScript da página | Baixa |
| `05-actividades.drawio` | Fluxo de actividades da publicação e da consulta | Os fluxos existem na API e na interface | Correspondência geral reportada no I8.4 | Não foi refeita a leitura de cada acção neste dossier | Conferir a legenda na redacção se o capítulo citar o diagrama | Média, só se for citado |
| `06-sequencia.drawio` | Mensagem `7.1. 403 / 422` | Actor inexistente ou sem representação responde 404, «Actor não encontrado.» O 422 continua a ser erro de validação | Divergente | 403 revelaria a existência do recurso. A API foi mantida em 404 opaco | Substituir 403 por 404 na figura ou na legenda, e conservar 422 para validação | Alta |
| `07-estados-oferta.drawio` | Rascunho, publicada, suspensa, retirada, transição `republicar [revalidar requisitos]` | Os quatro estados e `POST .../publish` a partir de `suspended` | Correspondem | Nenhuma na transição | Nenhuma | — |
| `07-estados-oferta.drawio` | Nota: a enumeração e a republicação carecem de aprovação | A republicação está implementada e testada desde o I4 | Desactualizada | A nota contradiz o código da tag | Retirar a nota na versão da monografia | Alta |
| `07-estados-oferta.drawio` | Disponibilidade desenhada à parte do ciclo, se a figura a tratar como atributo | `availability` é coluna, não estado de `OfferStatus` | Correspondem, na leitura do I8.4 | Confundir as duas no texto seria erro de redacção, não do código | Manter a distinção | Média |

Não se recomenda acrescentar aos diagramas encomendas, frete, pagamentos, backoffice ou armazenamento de ficheiros. Essas exclusões continuam de fora do protótipo.

Há também `02-classes.svg` ao lado do `.drawio`. Qualquer correcção futura tem de actualizar o par, mais o SVG em `svg/`. Este dossier não os edita.


---

# 9. Verificação e testes

As suites não foram executadas de novo para este dossier. Os números automatizados são os reportados no I8.3 e conservados no I8.4 e no I9. Os números manuais são os registados pelo estudante.

## 9.1. Verificação automatizada

Fonte: `docs/evidencias/I8.3/relatorio-final.md`, com os registos `pytest-resultados.txt`, `playwright-resultados.txt` e `build-compose.txt`.

| Suite | Resultado reportado | Repetição |
| --- | --- | --- |
| Backend, pytest | 280 aprovados em 73,42 s e, a seguir, 280 aprovados em 71,49 s | Duas execuções consecutivas sem falhas |
| Ponta a ponta, Playwright | 68 aprovados em 7,4 min e 68 aprovados em 7,6 min | Duas execuções consecutivas sem falhas, sem build em paralelo |
| Total | 348 casos automatizados aprovados | A soma é 280 mais 68. Não é percentagem de cobertura de código |
| Build da interface | Duas invocações com saída 0, Next.js 15.5.29 | Uma suite sobreposta a uma build foi interrompida por `routes-manifest.json` em falta e o relatório não a conta |

O I8.3 declara que nenhum ficheiro de produção foi alterado nessa correcção. Os testes é que passaram a esperar o estado visível. Alembic nessa execução: `0008_offer_status_events`.

Tipos de teste presentes no repositório:

- Backend, em `backend/tests/`: identidade, autenticação, autorização, papéis, produtos, ofertas, contactos, publicação, ofertas públicas, eventos de oferta, concorrência da publicação e a migração de cobertura e imagem.
- Ponta a ponta, em `frontend/e2e/`: autenticação, actores, produtos, ofertas, descoberta pública, contactos e o percurso de cobertura do I8.1.

Ferramentas: pytest `9.2.0` e Playwright `1.65.1`, versões declaradas. O relatório I8.3 não publica uma percentagem de linhas ou de ramos cobertos. A quantidade de testes não deve ser convertida nessa percentagem.

Cobertura funcional demonstrada por esses testes, no sentido de comportamento exercido e não de cobertura de código: sessão, representação, papéis, produtos, ciclo da oferta, pesquisa pública, contacto privado, concessão, revogação e rasto da transição. O RNF-02 ficou classificado como validado no texto da SRS, por percursos de teclado nos formulários, e o relatório diz que isso não é WCAG.

Limitações desta verificação: um cliente apenas na medição de tempo; mediana de cerca de 22 ms em `GET /public/offers` com 21 ofertas, relógio que inclui o arranque do `curl` (`docs/evidencias/I8.3/desempenho.md`); não é teste de carga e não cria limiar. O soft 404 da página pública não entra na contagem dos 27 requisitos.

## 9.2. Verificação manual pelo estudante

Fonte: `docs/evidencias/I9/relatorio-final.md`, `casos-de-teste.md`, `registo-resultados.csv` e `parecer-aceitacao.md`. Executor: o estudante autor. Não houve participantes externos. Não é avaliação de usabilidade nem validação com utilizadores finais.

| Resultado | Quantidade |
| --- | ---: |
| Executados | 30 |
| Aprovados | 30 |
| Reprovados | 0 |
| Bloqueados | 0 |
| Não executados | 0 |
| Prioridade alta | 22 |
| Prioridade média | 8 |
| Capturas originais | 51 |
| Capturas versionadas | 31 |
| Capturas só em arquivo local | 20 |

Domínios, todos aprovados: autenticação e sessão, 4; actores e representação, 5; produtos, 4; ofertas, 7; descoberta pública, 4; contactos, 4; qualidade e persistência, 2.

Ambiente isolado, confirmado na captura CT-30-01.png: projecto `kaivita-avaliacao`, volume `kaivita-avaliacao-pgdata`, base `kaivita_avaliacao`, portas 5436, 8020 e 3020, API saudável, Alembic `0008_offer_status_events`. Contagens finais nessa captura: 3 contas, 3 actores, 5 produtos, 5 ofertas, 5 contactos, 4 autorizações e 9 eventos. As contagens da preparação do I9 eram 3, 2, 2, 2, 2, 1 e 1. As contagens imediatamente anteriores ao reinício não estão documentadas.

Instrumentos: plano, casos, guia, matriz, CSV, XLSX do estudante, registo de incidentes e critérios de aceitação, em `docs/evidencias/I9/`. O XLSX não foi alterado na consolidação. O CSV foi reconciliado. A referência `T-13-02.png` do XLSX corresponde ao ficheiro `CT-13-02.png`.

Desvios que não mudaram a classificação Aprovado:

- CT-04: o procedimento pedia Organização; o estudante criou Pessoa.
- CT-07: a frase inicial podia ler-se como proibição global de criar actores. O formulário Novo actor está visível. A conta não acede aos actores que não representa.
- CT-11: o estudante indicou Unsplash. A referência visível na captura é da Vecteezy. A licença Unsplash não fica associada a esse ficheiro.
- CT-19: a API respondeu 404 na captura CT-19-03.png. O código HTTP da página não foi medido pelo estudante.
- CT-21: as capturas mostram estado, visibilidade, revisão e o número. Não mostram histórico, finalidade nem aviso. Esses elementos estão em CT-22-01.png.
- CT-29: o estudante confirmou teclado, foco, formulário vazio e responsividade. As imagens mostram a largura de 360 px e não mostram o Tab.

Critério de aceitação aplicado no parecer: casos aplicáveis executados, prioridades altas e médias aprovadas, sem defeito bloqueador, limitações escritas, rastreabilidade e suites do I8.3 conservadas. Resultado: aprovado com limitações, para demonstração académica.

## 9.3. Rastreabilidade normativa

Fonte: `docs/evidencias/I8.4/matriz-rastreabilidade-final.md` e `matriz-casos-de-uso-final.md`. A verificação manual não reclassificou estes números.

| Grupo | Resultado |
| --- | --- |
| RF | 10/10 |
| RB | 10/10 |
| RNF | 6/7 |
| Total dos requisitos numerados | 26/27, isto é 96,3% |
| Casos de uso | UC-01 a UC-08, validados tecnicamente |
| RNF-06 | Parcial. A ocultação do contacto funciona. Falta o calendário de retenção para dados reais |
| Q-06 | Parcialmente aberta. Não entra no denominador |

Os oito casos de uso não se somam aos 27 requisitos. São outra dimensão: os requisitos dizem o que o sistema deve cumprir; os casos de uso dizem os percursos da SRS. Somá-los produziria um total que a especificação não define.


---

# 10. Resultados e limitações

## 10.1. O que foi demonstrado

Resultado funcional, no código da tag `v1.0.0`: uma conta representa um actor, o actor acumula papéis, o produtor com gestão regista produtos e ofertas, o visitante pesquisa ofertas elegíveis, e o contacto só aparece com autorização vigente. O ciclo da oferta distingue rascunho, publicada, suspensa e retirada. A retirada não volta atrás. A republicação revalida a oferta suspensa.

Resultado de verificação automatizada, reportado no I8.3 e não repetido aqui: 280 testes de backend e 68 de ponta a ponta, duas vezes cada, sem falhas na sequência que o relatório conta. Total 348. Isto não é cobertura de código.

Resultado de verificação manual, registado pelo estudante no I9: 30 de 30 casos aprovados, 22 de prioridade alta e 8 de prioridade média. Parecer: aprovado com limitações.

Conformidade com a especificação: 26 de 27 requisitos numerados da SRS v1.1, 96,3%. Os oito casos de uso estão validados tecnicamente. RNF-06 permanece parcial. Q-06 permanece parcialmente aberta e fora dessa fracção.

## 10.2. O que não foi demonstrado

Não há evidência, neste repositório, de aumento de vendas, redução de perdas, melhoria de rendimento ou aceitação pelos produtores e compradores. Esses efeitos não foram medidos. A verificação pelo estudante é a evidência funcional adoptada para o âmbito académico, por orientação do autor registada no relatório do I9. A avaliação com as pessoas entrevistadas na fase exploratória e com potenciais compradores é recomendação de trabalho futuro, não condição da aceitação já emitida.

## 10.3. Limitações que o texto deve conservar

Técnicas, já escritas no I8.4 e no I9:

- RNF-06 parcial: projecção mínima e revogação sim; calendário de retenção para dados reais, não.
- Texto livre e fotografias podem conter dados pessoais. A aplicação avisa e não os detecta.
- A fotografia é um URL externo. A declaração é do representante. A licença do ficheiro da cebola de verificação não ficou confirmada como Unsplash. A do tomate de demonstração também não está confirmada.
- A ficha pública pode responder HTTP 200 com «Oferta não encontrada.», enquanto a API responde 404.
- Terminar a sessão apaga o cookie e não revoga o JWT.
- Subsiste uma corrida possível entre a revogação da representação e uma escrita já iniciada.
- O desempenho medido é de um cliente, em condições limitadas, sem limiar aprovado.
- O Compose local não usa TLS.
- Não houve implantação nem validação em produção.
- O papel de produtor não é um `CHECK` da base.
- Uma autorização cobre um contacto de cada vez.

Metodológicas:

- Não foi aplicada, com evidência documental, uma metodologia formal integral.
- A verificação manual tem um único executor, o autor.
- Várias frases do estudante não estão legíveis na captura correspondente. A classificação não foi alterada, e a lacuna ficou escrita.
- Vinte capturas não podem ser publicadas. A figura da monografia não as substitui por uma imagem nova.
- O `README.md` da tag está atrás do código.

Trabalho futuro, sem reabrir a aceitação: avaliação com produtores entrevistados e potenciais compradores; calendário de retenção se houver dados reais; confirmação da licença de cada fotografia antes de a reproduzir; actualização dos diagramas nas divergências de prioridade alta; eventual revogação do JWT se o âmbito deixar de ser o do protótipo.


---

# 11. Evidências para a monografia

Só entram figuras cujo PNG está versionado. A lista versionada é a de `git ls-files` na tag, coincidente com a secção de elegíveis, e a lista local é a de `docs/evidencias/I9/inventario-capturas.md` depois do commit `8d7deef`. Não fabricar capturas. Não usar as 20 excluídas, mesmo quando o texto do I9 as recomendava para a monografia: CT-08-01, CT-11-02, CT-19-01 e CT-19-02 estão nessa situação e ficam de fora.

Legenda proposta em português, para o responsável adaptar ao estilo do capítulo.

| Ficheiro | Caso | O que a imagem mostra | Legenda proposta |
| --- | --- | --- | --- |
| `docs/evidencias/I9/capturas/CT-01-01.png` | CT-01 | Formulário de entrada vazio depois de um pedido a página privada | Pedido de página privada reencaminhado para a autenticação |
| `docs/evidencias/I9/capturas/CT-02-01.png` | CT-02 | Mensagem «Credenciais inválidas.», campos vazios | Rejeição de credenciais inválidas |
| `docs/evidencias/I9/capturas/CT-03-01.png` | CT-03 | Início com a sessão do produtor sintético | Sessão iniciada no ambiente de avaliação |
| `docs/evidencias/I9/capturas/CT-04-01.png` | CT-04 | Lista com a Banca, tipo Pessoa, e a Cooperativa, tipo Organização | Dois actores coexistentes, com o desvio de tipo registado no CT-04 |
| `docs/evidencias/I9/capturas/CT-06-01.png` | CT-06 | Ficha da Banca com área de actuação e três papéis | Área de actuação distinta da localização e papéis acumulados |
| `docs/evidencias/I9/capturas/CT-06-02.png` | CT-06 | Os mesmos dados, já sem o papel Parceiro | Substituição do conjunto de papéis, mantendo a representação de gestão |
| `docs/evidencias/I9/capturas/CT-09-01.png` | CT-09 | Cebola activa, sem referência de imagem | Produto registado sem fotografia |
| `docs/evidencias/I9/capturas/CT-11-01.png` | CT-11 | Endereço HTTP recusado | A referência de imagem tem de ser HTTPS |
| `docs/evidencias/I9/capturas/CT-12-01.png` | CT-12 | Oferta em rascunho, campos por preencher | Rascunho incompleto, ainda não publicável |
| `docs/evidencias/I9/capturas/CT-13-01.png` | CT-13 | Preço `abc` e alerta de publicação incompleta | Publicação recusada com preço inválido no formulário |
| `docs/evidencias/I9/capturas/CT-14-01.png` | CT-14 | Oferta publicada, 80 MZN, 4 kg | Oferta publicada com preço, quantidade e disponibilidade |
| `docs/evidencias/I9/capturas/CT-15-02.png` | CT-15 | Preço vazio e alerta de oferta publicada inválida | Uma oferta publicada não pode perder os campos obrigatórios |
| `docs/evidencias/I9/capturas/CT-20-01.png` | CT-20 | WhatsApp sintético, activo, privado, revisão 1 | Contacto comercial ainda não autorizado para divulgação |
| `docs/evidencias/I9/capturas/CT-21-01.png` | CT-21 | O mesmo contacto, visibilidade pública, revisão 1 | Contacto marcado para divulgação. A imagem não mostra a finalidade nem o aviso |
| `docs/evidencias/I9/capturas/CT-22-01.png` | CT-22 | Histórico revogado, finalidade, aviso v1, motivo manual | Revogação manual da autorização de divulgação |
| `docs/evidencias/I9/capturas/CT-23-01.png` | CT-23 | Valor alterado e motivo «Alteração do contacto» | A alteração do contacto revoga a autorização vigente |
| `docs/evidencias/I9/capturas/CT-24-01.png` | CT-24 | Cebola suspensa na lista privada | Oferta suspensa, fora da consulta pública |
| `docs/evidencias/I9/capturas/CT-24-02.png` | CT-24 | Pesquisa pública da Cebola com zero ofertas | A pesquisa pública não devolve a oferta suspensa |
| `docs/evidencias/I9/capturas/CT-25-01.png` | CT-25 | Couve retirada, com a mensagem de retirada definitiva | A retirada conserva o registo e não admite regresso |
| `docs/evidencias/I9/capturas/CT-26-02.png` | CT-26 | Milho ainda publicado, com aviso de produto arquivado | Arquivar o produto não apaga a oferta já publicada |
| `docs/evidencias/I9/capturas/CT-27-01.png` | CT-27 | Selector de nova oferta sem o Milho | O produto arquivado não entra numa oferta nova |
| `docs/evidencias/I9/capturas/CT-27-03.png` | CT-27 | Milho retirado, com o aviso de arquivo | Retirada da oferta depois do arquivo do produto |
| `docs/evidencias/I9/capturas/CT-29-01.png` | CT-29 | Lista privada à largura de 360 px | A lista de ofertas na largura de 360 píxeis |
| `docs/evidencias/I9/capturas/CT-30-01.png` | CT-30 | Terminal com saúde, Alembic e contagens | Persistência do ambiente de avaliação depois do reinício |
| `docs/evidencias/I9/capturas/CT-30-02.png` | CT-30 | Couve e Milho retirados, Cebola publicada | Os estados das ofertas mantêm-se depois do reinício |

CT-05-01, CT-10-01, CT-13-02, CT-15-01, CT-26-01 e CT-27-02 também estão versionados. São alternativas ou enquadramentos parciais. Não são necessários se as figuras da tabela entrarem.

## Lacunas de figura

Não há captura elegível para:

- a ficha pública com oferta e contacto visíveis, porque as existentes incluem a fotografia de licença não confirmada;
- a mensagem pública «Oferta não encontrada.» e a pesquisa sem o rascunho do feijão, porque CT-19-01.png, CT-19-02.png e CT-19-03.png têm a barra de favoritos;
- o isolamento do comprador e da conta de consulta, pela mesma barra, em CT-07 e CT-08;
- a declaração gravada junto da fotografia, em CT-11-02.png;
- o término de sessão, em CT-28-01.png, por ter a palavra-passe preenchida e mascarada;
- a navegação por teclado e a validação do formulário vazio, que o estudante confirmou por escrito e as imagens não mostram;
- a execução do pytest ou do Playwright. A evidência é textual, em `docs/evidencias/I8.3/pytest-resultados.txt` e `playwright-resultados.txt`.

Esses percursos descrevem-se em texto, com a fonte do caso ou do relatório. Não se recorta uma captura excluída para a fazer parecer elegível: o original local mantém-se intacto e fora do capítulo.


---

# 12. Matriz de fontes técnicas

As referências são internas. Servem para o responsável confirmar a frase no repositório. Não entram na bibliografia científica como fontes externas.

| Afirmação | Fonte primária | Fonte de verificação | Leitura |
| --- | --- | --- | --- |
| Tag funcional `v1.0.0` no commit `724338a` | Git | `git rev-parse v1.0.0` | Comprovada |
| Commit `8d7deef` só documental | `git diff --stat v1.0.0 HEAD` | os dois ficheiros do I9 | Comprovada |
| Três processos e BFF no Next.js | `compose.yaml`, `frontend/lib/session.ts` | `docs/evidencias` não substituem o código | Comprovada no código |
| Cabeça Alembic `0008_offer_status_events` | `backend/alembic/versions/0008_offer_status_events.py` | CT-30-01.png, reportada | Código comprovado; captura reportada |
| Argon2id e parâmetros | `backend/app/passwords.py` | `backend/tests/test_auth.py` no conjunto I8.3 | Código comprovado; execução reportada |
| JWT sem permissões | `backend/app/tokens.py` | o mesmo | Comprovada no código |
| 404 opaco | `backend/app/actors.py`, `authorization.py` | CT-07, captura local | Código comprovado; figura não publicável |
| `coverage_area` | `identity.py`, migração `0007` | CT-06-01.png | Comprovada |
| Declaração de direitos | `products.py`, `ck_products_image_rights` | CT-11; licença do ficheiro não confirmada | Mecanismo comprovado; licença não confirmada |
| Transições de oferta | `offers.py`, `ck_offer_status_events_transition` | `test_offers.py`, reportado | Código comprovado |
| Histórico de autorizações sem o valor | `publication.py` | CT-22-01.png, CT-23-01.png | Comprovada |
| Commit antes da resposta | `backend/app/db.py` | relatório do I5.5 no histórico `4d049b1` | Código comprovado |
| Log sem query string | `backend/app/access_log.py` | `docs/evidencias/I8.2/logs-verificacao.txt` | Código comprovado; log reportado |
| 280 e 68, duas vezes | `docs/evidencias/I8.3/relatorio-final.md` | ficheiros de resultado na mesma pasta | Reportada. Não reexecutada |
| 26/27 e RNF-06 parcial | `docs/evidencias/I8.4/matriz-rastreabilidade-final.md` | parecer I9, que não os altera | Reportada e conservada |
| Oito casos de uso | `docs/evidencias/I8.4/matriz-casos-de-uso-final.md` | diagrama `01B` | Reportada; nomes conferidos no diagrama |
| 30/30 manuais | `docs/evidencias/I9/relatorio-final.md` e CSV | parecer | Reportada pelo estudante |
| 31 e 20 capturas | `inventario-capturas.md` e `git ls-files` | inspecção I9.3 | Comprovada na reconciliação posterior |
| Diagramas desactualizados em pontos altos | `docs/srs/diagramas/` | capítulo 8 deste dossier | Comprovada nos rótulos lidos; actividades em leitura geral |
| README atrás do código | `README.md` | comparação com `main.py` e a migração `0008` | Comprovada |
| Ausência de efeito sobre vendas ou perdas | não há instrumento disso no I8 nem no I9 | parecer e síntese do I9 | Não confirmado, e não deve ser afirmado |
| Q-06 | `docs/evidencias/I8.2/retencao-q06.md` | limitações I8.4 | Proposta reportada, não decisão |

Quando o capítulo da monografia citar um número, o caminho desta tabela deve ser o que o autor confere. Se o caminho e o código divergirem, prevalece o código da tag `v1.0.0`.