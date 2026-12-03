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
