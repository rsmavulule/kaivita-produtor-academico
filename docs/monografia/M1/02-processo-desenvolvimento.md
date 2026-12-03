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
