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
