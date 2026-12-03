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
