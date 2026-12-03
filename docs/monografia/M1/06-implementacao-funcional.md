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
