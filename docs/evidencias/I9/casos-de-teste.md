# Casos de teste manuais — I9

Trinta casos, por executar. A ordem dos identificadores é a ordem da
sessão. Dados, janelas e regras de paragem estão em
`guia-execucao-estudante.md`.

Classificação inicial, antes da execução: **Não executado**.
Depois da execução pelo estudante, em 2 de Dezembro de 2026, os 30 casos
ficaram **Aprovado**. As notas marcadas «Reconciliação I9.3» foram
acrescentadas na consolidação e não substituem o procedimento planeado
nem o texto que o estudante escreveu.

Preencher, durante a execução, o resultado observado, a classificação e
as observações. Usar só: Não executado, Aprovado, Reprovado, Bloqueado.
O mesmo texto vai para `registo-resultados.csv`.

Não alterar a Cooperativa Sintética da Avaliação, o Tomate de
demonstração, o Feijão de demonstração, a oferta publicada do tomate,
o rascunho do feijão nem os dois contactos iniciais. Esses registos são
o controlo.

---

## CT-01 — Protecção das páginas privadas

- **Objectivo:** Confirmar que, sem sessão, a área privada não abre.
- **Requisitos e casos de uso:** RF-08, RNF-03. UC-01.
- **Prioridade:** Alta.
- **Pré-condições:** Interface em http://127.0.0.1:3020. Nesta janela ainda não há sessão. Se já houver, usar outra janela limpa e deixar a sessão existente para o fim da sessão de testes.
- **Conta:** Nenhuma.
- **Dados:** Endereços `/inicio`, `/actores` e `/ofertas`.
- **Passos:**
  1. Abrir http://127.0.0.1:3020/inicio.
  2. Abrir http://127.0.0.1:3020/actores.
  3. Abrir http://127.0.0.1:3020/ofertas.
- **Resultado esperado:** Os dois primeiros endereços terminam em `/login`, com o formulário Email, Palavra-passe e Entrar. `/ofertas` abre a pesquisa pública, sem pedir entrada.
- **Evidência:** `CT-01-01.png` com o login depois de pedir `/inicio`. `CT-01-02.png` com a página pública de ofertas.
- **Resultado observado:** Os dois primeiros endereços terminam em `/login`, com o formulário Email, Palavra-passe e Entrar. `/ofertas` abre a pesquisa pública, sem pedir entrada.
- **Classificação:** Aprovado.
- **Observações:**

## CT-02 — Credenciais inválidas

- **Objectivo:** Confirmar que uma palavra-passe errada não abre sessão.
- **Requisitos e casos de uso:** RF-08, RNF-03. UC-01.
- **Prioridade:** Alta.
- **Pré-condições:** CT-01. Continuar sem sessão.
- **Conta:** Produtor, com a palavra-passe errada de propósito.
- **Dados:** Email `produtor@avaliacao.example`. Palavra-passe escrita no formulário: `errada-verificacao`. Não a gravar em captura que mostre o campo depois de preenchido; o campo é do tipo password.
- **Passos:**
  1. Em http://127.0.0.1:3020/login, preencher o email do produtor e a palavra-passe errada.
  2. Carregar em Entrar.
  3. Tentar abrir http://127.0.0.1:3020/inicio.
- **Resultado esperado:** Permanece uma mensagem «Credenciais inválidas.» O endereço continua em `/login`. O passo 3 volta a `/login`.
- **Evidência:** `CT-02-01.png` com a mensagem e sem revelar a palavra-passe.
- **Resultado observado:** Permanece uma mensagem «Credenciais inválidas.» O endereço continua em `/login`. O passo 3 volta a `/login`.
- **Classificação:** Aprovado.
- **Observações:**

## CT-03 — Login válido do produtor

- **Objectivo:** Abrir a sessão da conta que vai executar a maior parte dos casos.
- **Requisitos e casos de uso:** RF-08, RNF-03. UC-01.
- **Prioridade:** Alta.
- **Pré-condições:** CT-02. Palavra-passe lida em `.env.avaliacao`, variável `AVALIACAO_PASSWORD_PRODUTOR`.
- **Conta:** Produtor. Janela normal. Esta janela mantém-se até ao CT-28.
- **Dados:** Email `produtor@avaliacao.example` e a palavra-passe local dessa variável.
- **Passos:**
  1. Preencher o email e a palavra-passe correcta.
  2. Carregar em Entrar.
  3. Ler o início e abrir Actores.
- **Resultado esperado:** O endereço passa a `/inicio`. O texto indica a entrada como `produtor@avaliacao.example`. Em Actores aparece «Cooperativa Sintética da Avaliação», com o distintivo Gestão. Há o formulário Novo actor.
- **Evidência:** `CT-03-01.png` do início, com o email da conta e sem a palavra-passe.
- **Resultado observado:** O endereço passa a `/inicio`. O texto indica a entrada como `produtor@avaliacao.example`. Em Actores aparece «Cooperativa Sintética da Avaliação», com o distintivo Gestão. Há o formulário Novo actor.
- **Classificação:** Aprovado.
- **Observações:**

## CT-04 — Registo de actor

- **Objectivo:** Criar o actor de trabalho, distinto da cooperativa de controlo.
- **Requisitos e casos de uso:** RF-01, RF-08. UC-02.
- **Prioridade:** Alta.
- **Pré-condições:** CT-03, na janela do produtor.
- **Conta:** Produtor.
- **Dados:** Tipo Organização. Nome `Banca Sintética do Estudante`. Localização geral `Localidade de verificação`. Área de actuação `Zona de verificação`. Papel Produtor, e só esse.
- **Passos:**
  1. Em http://127.0.0.1:3020/actores, escolher Organização.
  2. Preencher nome, localização e área.
  3. Marcar só Produtor.
  4. Carregar em Criar actor.
  5. Voltar a Actores e confirmar as duas entradas.
- **Resultado esperado:** Abre a ficha da Banca, com o distintivo Gestão, o tipo Organização, a localização e a área indicadas, e o papel Produtor. A lista mostra a Banca e a Cooperativa. Copiar o endereço da ficha da Banca para a folha de percurso do guia.
- **Evidência:** `CT-04-01.png` da ficha acabada de criar.
- **Resultado observado:** Abre a ficha da Banca, com o distintivo Gestão, o tipo Pessoa, a localização e a área indicadas, e o papel Produtor. A lista mostra a Banca e a Cooperativa.
- **Classificação:** Aprovado.
- **Observações:** Tipo de organização, seleccionei "Pessoa", em vez de "Organização", conforme o caso de teste. Reconciliação I9.3: o procedimento planeado continua a indicar Organização. O desvio fica registado e a classificação mantém-se Aprovado. CT-04-01.png é a lista de actores, não a ficha individual: mostra Banca, Pessoa, Localidade de verificação, Gestão, e a Cooperativa como Organização. O papel comercial Produtor não está nesse enquadramento; aparece depois em CT-06-01.png.

## CT-05 — Actualização do perfil e da área de actuação

- **Objectivo:** Alterar a localização e a área sem as fundir, e ver o efeito mais tarde na oferta pública.
- **Requisitos e casos de uso:** RF-01. UC-02.
- **Prioridade:** Média.
- **Pré-condições:** CT-04. Ficha da Banca.
- **Conta:** Produtor.
- **Dados:** Nome mantém-se `Banca Sintética do Estudante`. Localização geral `Localidade de verificação actualizada`. Área de actuação `Corredor sintético de verificação`.
- **Passos:**
  1. No formulário Perfil, substituir a localização e a área pelos valores novos. Deixar o nome.
  2. Carregar em Guardar perfil.
  3. Recarregar a ficha.
- **Resultado esperado:** O título continua a ser a Banca. A localização e a área mostram os valores novos, diferentes um do outro. A cooperativa, se for aberta a seguir, conserva «Localidade fictícia de demonstração» e «Área sintética de demonstração».
- **Evidência:** `CT-05-01.png` da Banca depois de recarregar.
- **Resultado observado:** O título continua a ser a Banca. A localização e a área mostram os valores novos, diferentes um do outro. A cooperativa, se for aberta a seguir, conserva «Localidade fictícia de demonstração» e «Área sintética de demonstração»
- **Classificação:** Aprovado.
- **Observações:**

## CT-06 — Gestão dos papéis comerciais

- **Objectivo:** Associar vários papéis ao mesmo actor e substituir o conjunto sem criar outro actor.
- **Requisitos e casos de uso:** RF-09, RB-01. UC-03.
- **Prioridade:** Média.
- **Pré-condições:** CT-04. O papel Produtor tem de continuar marcado no fim, porque os casos seguintes criam produtos.
- **Conta:** Produtor, na ficha da Banca. O distintivo no topo é Gestão. Os papéis comerciais são o outro formulário.
- **Dados:** Primeiro conjunto: Produtor, Comprador e Parceiro. Segundo conjunto: Produtor e Comprador, sem Parceiro.
- **Passos:**
  1. Em Papéis, marcar Comprador e Parceiro e manter Produtor. Carregar em Substituir papéis.
  2. Ler a lista «Papéis comerciais» e o nome do actor.
  3. Desmarcar só Parceiro. Manter Produtor e Comprador. Substituir papéis outra vez.
- **Resultado esperado:** Depois do passo 1 a lista tem Produtor, Comprador e Parceiro, e o título continua a ser o mesmo actor. Depois do passo 3 a lista tem Produtor e Comprador, sem Parceiro. O distintivo no topo continua Gestão. Não aparece um segundo actor com o mesmo nome.
- **Evidência:** `CT-06-01.png` com os três papéis. `CT-06-02.png` com o conjunto final.
- **Resultado observado:** Depois do passo 1 a lista tem Produtor, Comprador e Parceiro, e o título continua a ser o mesmo actor. Depois do passo 3 a lista tem Produtor e Comprador, sem Parceiro. O distintivo no topo continua Gestão. Não aparece um segundo actor com o mesmo nome.
- **Classificação:** Aprovado.
- **Observações:**

## CT-07 — Isolamento entre actores

- **Objectivo:** Confirmar que a conta de comprador não vê nem altera os actores do produtor.
- **Requisitos e casos de uso:** RF-08, RB-03, RB-10, RNF-04. UC-02, UC-04.
- **Prioridade:** Alta.
- **Pré-condições:** CT-04. Janela normal ainda com o produtor. Abrir uma janela privada para este caso.
- **Conta:** Comprador, na janela privada. Palavra-passe em `AVALIACAO_PASSWORD_COMPRADOR`.
- **Dados:** Email `comprador@avaliacao.example`. Endereço da Banca copiado no CT-04. Endereço da cooperativa, a partir da lista do produtor.
- **Passos:**
  1. Na janela privada, entrar com o comprador.
  2. Abrir Actores. Não carregar em Criar actor.
  3. Colar o endereço da Banca.
  4. Colar o endereço da cooperativa.
  5. Voltar a Actores e abrir «Comprador Sintético da Avaliação». Abrir Ofertas.
  6. Terminar sessão nesta janela privada.
- **Resultado esperado:** A lista do comprador mostra só «Comprador Sintético da Avaliação», com Gestão. A Banca e a cooperativa respondem «Actor não encontrado.» Não há formulário de perfil desses actores. Nas ofertas do comprador, o texto indica que o registo exige gestão e o papel de produtor, e não há o botão Registar oferta. A frase da interface é «Actor não encontrado.» e não uma página intitulada acesso negado. Essa formulação é a recusa opaca já reconciliada no I8.4. O caso aprova-se se os dados dos outros actores não aparecerem e não forem editáveis.
- **Evidência:** `CT-07-01.png` da lista do comprador. `CT-07-02.png` de «Actor não encontrado.»
- **Resultado observado:** A lista do comprador mostra só «Comprador Sintético da Avaliação», com Gestão. A Banca e a cooperativa respondem «Actor não encontrado.» Não há formulário de perfil desses actores.
- **Classificação:** Aprovado.
- **Observações:** Texto original do estudante, conservado: «Comprador não cria, nem altera dados de actores, produtos nem ofertas.» Reconciliação I9.3, por esclarecimento complementar do estudante: a conta de comprador não está globalmente impedida de criar actores. CT-07-01.png mostra o formulário Novo actor. Conta, papel comercial e representação são distintos. A conta não acede aos actores que não representa. Criar produtos e ofertas exige representação adequada e o papel Produtor no actor correspondente. 

## CT-08 — Restrições da representação de consulta

- **Objectivo:** Confirmar que a conta de leitura vê a cooperativa e não a altera, e que não vê a Banca.
- **Requisitos e casos de uso:** RF-08, RB-01, RB-10. UC-02.
- **Prioridade:** Alta.
- **Pré-condições:** CT-04. Janela privada sem sessão, depois do CT-07.
- **Conta:** Consulta. Palavra-passe em `AVALIACAO_PASSWORD_CONSULTA`.
- **Dados:** Email `consulta@avaliacao.example`. Endereço da Banca.
- **Passos:**
  1. Entrar com a conta de consulta.
  2. Abrir Actores e depois a Cooperativa Sintética da Avaliação.
  3. Procurar os botões Guardar perfil, Substituir papéis, Registar produto, Registar oferta e Registar contacto.
  4. Colar o endereço da Banca.
  5. Terminar sessão na janela privada.
- **Resultado esperado:** A lista tem a cooperativa com o distintivo Leitura e não tem a Banca. Na ficha da cooperativa lê-se «Esta conta pode consultar o actor. A edição exige gestão.» Não há os botões de escrita. A Banca responde «Actor não encontrado.»
- **Evidência:** `CT-08-01.png` da ficha em leitura. `CT-08-02.png` da Banca inacessível a esta conta.
- **Resultado observado:** A lista tem a cooperativa com o distintivo Leitura e não tem a Banca. Na ficha da cooperativa lê-se «Esta conta pode consultar o actor. A edição exige gestão.» Não há os botões de escrita. A Banca responde «Actor não encontrado.»
- **Classificação:** Aprovado.
- **Observações:**

## CT-09 — Registo de produto

- **Objectivo:** Criar o produto principal, sem fotografia.
- **Requisitos e casos de uso:** RF-02, RB-02. UC-04.
- **Prioridade:** Alta.
- **Pré-condições:** CT-04 e CT-06 concluídos com o papel Produtor ainda presente. Janela do produtor.
- **Conta:** Produtor, na Banca.
- **Dados:** Nome `Cebola de verificação`. Descrição `Produto sintético criado na verificação do estudante. Não provém de um produtor real.` Categoria `hortaliça-verificacao`. Fotografia vazia. Declaração por marcar.
- **Passos:**
  1. Na Banca, abrir Produtos e Registar produto.
  2. Preencher nome, descrição e categoria. Deixar a fotografia vazia.
  3. Carregar em Registar produto.
- **Resultado esperado:** A ficha mostra o nome, a categoria, o distintivo Activo, «Referência da imagem: sem referência.» e «Declaração de direitos: não registada». Há o botão Criar oferta. Copiar o endereço do produto.
- **Evidência:** `CT-09-01.png` da ficha.
- **Resultado observado:** A ficha mostra o nome, a categoria, o distintivo Activo, «Referência da imagem: sem referência.» e «Declaração de direitos: não registada».
- **Classificação:** Aprovado.
- **Observações:**

## CT-10 — Actualização de produto

- **Objectivo:** Corrigir a descrição e a categoria do produto activo.
- **Requisitos e casos de uso:** RF-02. UC-04.
- **Prioridade:** Média.
- **Pré-condições:** CT-09.
- **Conta:** Produtor.
- **Dados:** Descrição nova `Produto sintético revisto na verificação manual. Não provém de um produtor real.` Categoria nova `hortaliça-verificacao`. O nome mantém-se. Se a categoria do CT-09 já for esta, alterar só a descrição e confirmar que a categoria permanece.
- **Passos:**
  1. No formulário Ficha, actualizar a descrição. Confirmar a categoria `hortaliça-verificacao`.
  2. Carregar em Guardar produto.
  3. Recarregar a página.
- **Resultado esperado:** O título continua «Cebola de verificação». A descrição nova e a categoria persistem. O estado continua Activo.
- **Evidência:** `CT-10-01.png` depois de recarregar.
- **Resultado observado:** O título continua «Cebola de verificação». A descrição nova e a categoria persistem. O estado continua Activo.
- **Classificação:** Aprovado.
- **Observações:**

## CT-11 — Fotografia e declaração de direitos

- **Objectivo:** Ver a recusa de um endereço que não é HTTPS público e, se houver um endereço com licença confirmada pelo autor, ver que a declaração segue essa fotografia.
- **Requisitos e casos de uso:** RF-02, RB-08.
- **Prioridade:** Média.
- **Pré-condições:** CT-09. Preparar antes, se existir, um endereço `https://` de uma fotografia própria ou de um ficheiro cuja linha de licença o autor tenha aberto e consiga citar. Não usar `Tomato_je.jpg`. Não usar endereços da rede local, `localhost` ou `127.0.0.1`.
- **Conta:** Produtor, na ficha da Cebola.
- **Dados:** Endereço inválido `http://example.com/cebola-verificacao.jpg`. Endereço válido: o que o autor tiver confirmado. Se não houver, a parte B não se executa.
- **Passos:**
  1. Na fotografia, escrever o endereço `http://`. Deixar a declaração desmarcada. Carregar em Guardar produto.
  2. Se não houver endereço HTTPS confirmado, parar aqui e classificar o caso como Bloqueado. Seguir para o CT-12 sem fotografia.
  3. Se houver, substituir pelo endereço HTTPS e guardar com a declaração desmarcada.
  4. Marcar «Declaro que possuo os direitos necessários ou autorização para utilizar esta fotografia.» Guardar outra vez. Se o endereço for alterado depois, a caixa desmarca-se e tem de ser marcada de novo.
- **Resultado esperado:** No passo 1 a página mostra «Referência de imagem inválida.» e a ficha continua «sem referência». No passo 3 a referência fica gravada e a declaração «não registada». No passo 4 a declaração fica «registada para esta fotografia». A aplicação regista a afirmação. Não verifica o titular nem o conteúdo da imagem. A imagem só se vê na oferta pública se o anfitrião responder; isso observa-se no CT-18 e não reprova este caso se o anfitrião falhar, desde que o texto da declaração esteja registado.
- **Evidência:** `CT-11-01.png` da recusa do `http://`. `CT-11-02.png` da declaração registada, se a parte B correr. Não incluir a fotografia na monografia como direito verificado sem a linha de licença que o autor leu.
- **Resultado observado:** No passo 1 a página mostra «Referência de imagem inválida.» e a ficha continua «sem referência». No passo 3 a referência fica gravada e a declaração «não registada». No passo 4 a declaração fica «registada para esta fotografia».
- **Classificação:** Aprovado.
- **Observações:** A imagem foi tirada de unsplash.com e em https://unsplash.com/about, declara "While crediting creators isn’t required, it’s a welcome gesture that supports the creators who share their work freely." Reconciliação I9.3: a declaração registada pela aplicação é a afirmação do representante. CT-11-02.png mostra a referência efectivamente gravada, `https://www.vecteezy.com/photo/10284156-fresh-onion-isolated-on-white-background`, e não um endereço Unsplash. A licença padrão do Unsplash não fica associada a este ficheiro. A consulta dessa página, na consolidação, identifica a fotografia «Fresh Onion isolated on white background», de Sirawut Wisutipaitoon, com o rótulo Free License da Vecteezy. O acordo da Vecteezy, lido na mesma consolidação, exige atribuição nessa licença gratuita. Não usar esta fotografia na monografia ao abrigo da licença Unsplash.

## CT-12 — Criação de rascunho incompleto

- **Objectivo:** Gravar uma oferta sem preço, quantidade, moeda, unidade nem disponibilidade.
- **Requisitos e casos de uso:** RF-03, RB-05. UC-05.
- **Prioridade:** Alta.
- **Pré-condições:** CT-09. A Cebola está activa.
- **Conta:** Produtor, na Banca.
- **Dados:** Produto `Cebola de verificação`. Preço, moeda, quantidade, unidade, disponibilidade e condições de entrega vazios.
- **Passos:**
  1. Em Ofertas da Banca, carregar em Registar oferta.
  2. Escolher a Cebola. Deixar o resto por preencher.
  3. Carregar em Registar oferta.
- **Resultado esperado:** A ficha fica com o distintivo Rascunho. Preço, quantidade e disponibilidade lêem-se «por preencher». Há o botão Publicar. Copiar o endereço da oferta.
- **Evidência:** `CT-12-01.png` do rascunho.
- **Resultado observado:** A ficha fica com o distintivo Rascunho. Preço, quantidade e disponibilidade lêem-se «por preencher». Há o botão Publicar. 
- **Classificação:** Aprovado.
- **Observações:**

## CT-13 — Rejeição de publicação incompleta e de valores inválidos

- **Objectivo:** A publicação e a gravação recusam oferta incompleta, preço inválido e quantidade zero marcada como disponível. O rascunho mantém-se.
- **Requisitos e casos de uso:** RF-03, RB-04, RB-05. UC-05.
- **Prioridade:** Alta.
- **Pré-condições:** CT-12, ainda em rascunho e por preencher.
- **Conta:** Produtor.
- **Dados:** Primeiro, o rascunho vazio. Depois preço `abc`, moeda `MZN`, quantidade `1`, unidade `kg`, disponibilidade Disponível. Por fim preço `10.00`, quantidade `0`, disponibilidade Disponível, mesma moeda e unidade.
- **Passos:**
  1. Carregar em Publicar sem preencher os campos.
  2. Preencher o preço `abc` e os restantes valores do segundo conjunto. Carregar em Guardar oferta.
  3. Corrigir para o terceiro conjunto, com quantidade zero e Disponível. Guardar oferta.
  4. Recarregar a ficha.
- **Resultado esperado:** O passo 1 mostra «A publicação exige preço, moeda, quantidade, unidade e disponibilidade válidos.» e o distintivo continua Rascunho. O passo 2 mostra «Preço inválido.» O passo 3 mostra «Quantidade zero não pode estar disponível.» Depois de recarregar, a oferta continua Rascunho e os campos comerciais continuam por preencher. Não fica publicada.
- **Evidência:** `CT-13-01.png` da recusa de publicação. `CT-13-02.png` da recusa de quantidade zero. Chega uma das duas se a outra estiver descrita na observação e for inequívoca; preferir as duas.
- **Resultado observado:** O passo 1 mostra «A publicação exige preço, moeda, quantidade, unidade e disponibilidade válidos.» e o distintivo continua Rascunho. O passo 2 mostra «Preço inválido.» O passo 3 mostra «Quantidade zero não pode estar disponível.» Depois de recarregar, a oferta continua Rascunho e os campos comerciais continuam por preencher. Não fica publicada.
- **Classificação:** Aprovado.
- **Observações:**

## CT-14 — Publicação válida

- **Objectivo:** Publicar a oferta da Cebola com os campos exigidos.
- **Requisitos e casos de uso:** RF-03, RB-04, RB-05. UC-05.
- **Prioridade:** Alta.
- **Pré-condições:** CT-13, rascunho ainda incompleto.
- **Conta:** Produtor.
- **Dados:** Preço `80.00`. Moeda `MZN`. Quantidade `4`. Unidade `kg`. Disponibilidade Disponível. Condições de entrega `Recolha combinada na localidade de verificação. Não inclui transporte.`
- **Passos:**
  1. Preencher esses campos no formulário Condições comerciais.
  2. Carregar em Guardar oferta.
  3. Carregar em Publicar.
- **Resultado esperado:** Depois de guardar, os valores aparecem na ficha e o estado ainda pode ser Rascunho. Depois de publicar, o distintivo é Publicada, o botão visível do ciclo é Suspender, e o botão Publicar deixa de estar. As condições aparecem como texto.
- **Evidência:** `CT-14-01.png` da oferta publicada.
- **Resultado observado:** Depois de guardar, os valores aparecem na ficha e o estado ainda pode ser Rascunho. Depois de publicar, o distintivo é Publicada, o botão visível do ciclo é Suspender, e o botão Publicar deixa de estar. As condições aparecem como texto.
- **Classificação:** Aprovado.
- **Observações:**

## CT-15 — Actualização de oferta publicada

- **Objectivo:** Corrigir uma oferta publicada, recusar que fique inválida e confirmar que indisponível não se anuncia como disponível.
- **Requisitos e casos de uso:** RF-03, RB-04, RB-06, RF-06. UC-05, UC-06, UC-08.
- **Prioridade:** Média.
- **Pré-condições:** CT-14, oferta Publicada. A janela privada pode estar sem sessão.
- **Conta:** Produtor na janela normal. Visitante na janela privada, só para ler o estado.
- **Dados:** Preço novo `75.50`. Condições novas `Recolha combinada, sem transporte e sem garantia de prazo.` No ensaio de recusa, apagar o preço. No ensaio de disponibilidade, escolher Indisponível e, no fim, voltar a Disponível.
- **Passos:**
  1. Ler o aviso de que uma oferta publicada tem de continuar válida.
  2. Mudar o preço para `75.50` e as condições para o texto novo. Guardar oferta.
  3. Apagar o preço e carregar outra vez em Guardar oferta.
  4. Recarregar a ficha. Repor o preço `75.50` se o passo 3 o tiver deixado vazio no formulário e o valor gravado continuar 75.50.
  5. Escolher Indisponível, manter a quantidade `4`, e guardar.
  6. Na janela privada, abrir a ficha pública da Cebola.
  7. Voltar à ficha privada, escolher outra vez Disponível e guardar.
- **Resultado esperado:** O passo 2 grava 75.50 MZN e o texto novo. O passo 3 mostra «A oferta publicada tem de permanecer válida.» O preço gravado continua 75.50 e o estado continua Publicada. O passo 6 mostra a oferta, com Disponibilidade Indisponível, e não a apresenta como Disponível. O passo 7 deixa outra vez Disponível, para os casos seguintes. Não há cálculo de frete nem botão de contratação de transporte. Uma oferta publicada e indisponível continua visível. Isso é o comportamento implementado, diferente de uma oferta suspensa, que o CT-24 tira da lista.
- **Evidência:** `CT-15-01.png` com o preço gravado. `CT-15-02.png` da recusa, se o passo 3 for executado.
- **Resultado observado:** passo 2 grava 75.50 MZN e o texto novo. O passo 3 mostra «A oferta publicada tem de permanecer válida.» O preço gravado continua 75.50 e o estado continua Publicada. O passo 6 mostra a oferta, com Disponibilidade Indisponível, e não a apresenta como Disponível. O passo 7 deixa outra vez Disponível, para os casos seguintes. Não há cálculo de frete nem botão de contratação de transporte. Uma oferta publicada e indisponível continua visível.
- **Classificação:** Aprovado.
- **Observações:**

## CT-16 — Consulta pública sem autenticação

- **Objectivo:** Ver as ofertas elegíveis sem sessão e confirmar que o rascunho do feijão não entra.
- **Requisitos e casos de uso:** RF-07, RB-06. UC-06.
- **Prioridade:** Alta.
- **Pré-condições:** CT-14. A Cebola está publicada. Janela privada sem login. A janela do produtor mantém-se.
- **Conta:** Nenhuma, na janela privada.
- **Dados:** http://127.0.0.1:3020/ofertas
- **Passos:**
  1. Abrir a lista pública.
  2. Procurar o texto «Cebola de verificação» e «Tomate de demonstração».
  3. Procurar «Feijão de demonstração».
- **Resultado esperado:** A página abre sem formulário de login. A Cebola e o Tomate aparecem como Disponíveis. O Feijão não aparece. A Cebola mostra a Banca, a localização actualizada e a área «Corredor sintético de verificação», se o CT-05 tiver sido aprovado. Se o CT-05 não tiver corrido, a área ainda é «Zona de verificação».
- **Evidência:** `CT-16-01.png` da lista sem sessão, onde se veja a Cebola e a ausência do Feijão.
- **Resultado observado:** A página abre sem formulário de login. A Cebola e o Tomate aparecem como Disponíveis. O Feijão não aparece. A Cebola mostra a Banca, a localização actualizada e a área «Corredor sintético de verificação»,
- **Classificação:** Aprovado.
- **Observações:**

## CT-17 — Pesquisa e filtragem

- **Objectivo:** Combinar texto, categoria e localização, e limpar os filtros.
- **Requisitos e casos de uso:** RF-04. UC-06.
- **Prioridade:** Média.
- **Pré-condições:** CT-16, na mesma janela privada, sem login.
- **Conta:** Nenhuma.
- **Dados:** Texto `cebola`. Categoria `hortaliça-verificacao`. Localização `verificação actualizada`.
- **Passos:**
  1. Pesquisar o texto `cebola`.
  2. Limpar e filtrar a categoria `hortaliça-verificacao`.
  3. Limpar e filtrar a localização `verificação actualizada`.
  4. Preencher os três campos ao mesmo tempo e pesquisar.
  5. Carregar em Limpar filtros.
- **Resultado esperado:** Os passos 1 a 4 mostram a Cebola e não mostram o Tomate. O passo 5 volta a mostrar o conjunto público, incluindo o Tomate. A pesquisa não tem filtro de área de actuação. Isso corresponde ao RF-04, que pede localização geral.
- **Evidência:** `CT-17-01.png` da pesquisa combinada.
- **Resultado observado:** Os passos 1 a 4 mostram a Cebola e não mostram o Tomate. O passo 5 volta a mostrar o conjunto público, incluindo o Tomate.
- **Classificação:** Aprovado.
- **Observações:**

## CT-18 — Ficha detalhada

- **Objectivo:** Ler a oferta pública da Cebola e a do Tomate, incluindo condições de entrega e contactos já existentes.
- **Requisitos e casos de uso:** RF-04, RF-05, RF-06, RB-08, RB-09. UC-06, UC-08.
- **Prioridade:** Alta.
- **Pré-condições:** CT-14. Os contactos novos da Banca ainda não existem. Janela privada sem login.
- **Conta:** Nenhuma.
- **Dados:** Ficha da Cebola a partir da lista. Ficha do Tomate a partir da lista.
- **Passos:**
  1. Abrir «Ver oferta de Cebola de verificação».
  2. Ler preço, quantidade, disponibilidade, condições, produtor, localização e área.
  3. Carregar em Ver contactos.
  4. Voltar à lista e abrir o Tomate. Carregar em Ver contactos.
  5. Se a imagem do tomate aparecer, não a copiar para a monografia como fotografia de direitos verificados.
- **Resultado esperado:** A Cebola mostra 75.50 MZN se o CT-15 tiver sido aprovado, ou 80.00 MZN se o CT-15 ainda não tiver alterado o preço. Quantidade 4 kg, Disponível, o texto de entrega, a Banca e a área gravada. Não há preço de frete nem acção de contratar transporte. Ver contactos, nesta altura, indica que não existem contactos comerciais disponíveis para esta oferta. No Tomate: 120.00 MZN, 10 kg, Disponível, «Recolha na localidade fictícia. Não inclui transporte.», área «Área sintética de demonstração». Ver contactos mostra `contacto.sintetico@avaliacao.example` e não mostra `+99955501001`. Se a imagem do tomate não carregar, a ficha textual permanece. A licença de `Tomato_je.jpg` continua por confirmar.
- **Evidência:** `CT-18-01.png` da ficha da Cebola. `CT-18-02.png` dos contactos do Tomate, só com o email sintético. Se a fotografia do tomate sair na captura, a legenda da monografia tem de dizer que a licença não foi confirmada.
- **Resultado observado:** A Cebola mostra todos detalhes conforme foi criado, sem contacto comercial e o Tomate mostra todos detalhes conforme foi criado, com contacto comercial email.
- **Classificação:** Aprovado.
- **Observações:** Reconciliação I9.3. Leitura de CT-18-01.png, para além da frase do estudante: preço 75.50 MZN, quantidade 4 kg, Disponível, condições «Recolha combinada, sem transporte e sem garantia de prazo.», produtor Banca Sintética do Estudante, tipo Pessoa, localização «Localidade de verificação actualizada», área «Corredor sintético de verificação», fotografia apresentada. Leitura de CT-18-02.png: 120.00 MZN, 10 kg, Disponível, «Recolha na localidade fictícia. Não inclui transporte.», Cooperativa Sintética da Avaliação, Organização, «Localidade fictícia de demonstração», «Área sintética de demonstração», email `contacto.sintetico@avaliacao.example`, fotografia apresentada. A ausência de contacto na cebola refere-se a este momento. CT-21-02.png mostra depois o WhatsApp. As fotografias não têm licença confirmada para a monografia.

## CT-19 — Ocultação de ofertas não elegíveis

- **Objectivo:** O rascunho do feijão e um endereço sem oferta não se apresentam como oferta consultável.
- **Requisitos e casos de uso:** RF-07, RB-06. UC-06.
- **Prioridade:** Alta.
- **Pré-condições:** CT-16. Janela privada sem login. Não é preciso SQL.
- **Conta:** Nenhuma.
- **Dados:** Texto `Feijão`. Categoria `leguminosa`. Endereço http://127.0.0.1:3020/ofertas/00000000-0000-4000-8000-000000000099
- **Passos:**
  1. Pesquisar `Feijão`.
  2. Limpar e filtrar a categoria `leguminosa`.
  3. Abrir o endereço inexistente indicado nos dados.
- **Resultado esperado:** Os passos 1 e 2 mostram «Nenhuma oferta corresponde à pesquisa.» O passo 3 mostra o título «Oferta não encontrada.» e o texto «Oferta não encontrada.» Não mostra preço, produto nem contactos. A página Next.js pode responder HTTP 200 com esse texto, enquanto a API responde 404. É o soft 404 já registado. Se o texto estiver correcto, o caso aprova-se e a observação menciona o soft 404. Não é defeito bloqueador.
- **Evidência:** `CT-19-01.png` da pesquisa do feijão. `CT-19-02.png` de «Oferta não encontrada.»
- **Resultado observado:** Os passos 1 e 2 mostram «Nenhuma oferta corresponde à pesquisa.» O passo 3 mostra o título «Oferta não encontrada.» e o texto «Oferta não encontrada.» Não mostra preço, produto nem contactos.
- **Classificação:** Aprovado.
- **Observações:** A API responde 404. Reconciliação I9.3: CT-19-03.png mostra o estudante a obter, na documentação da API, o código 404 e o corpo «Oferta não encontrada.» para o identificador usado no caso. CT-19-02.png mostra a página com a mesma mensagem e não mede o código HTTP da interface. Não se atribui à página o valor HTTP 200: essa medição não está nas capturas. A distinção conhecida mantém-se: a API responde 404 e a página pode responder HTTP 200 com o mesmo texto.

## CT-20 — Registo privado de contacto

- **Objectivo:** Registar um contacto da Banca sem o divulgar.
- **Requisitos e casos de uso:** RF-10, RB-07. UC-07.
- **Prioridade:** Alta.
- **Pré-condições:** CT-14, oferta da Cebola publicada. Janela do produtor.
- **Conta:** Produtor, na Banca.
- **Dados:** Canal WhatsApp. Valor `+99955501901`.
- **Passos:**
  1. Em Contactos comerciais da Banca, Registar contacto.
  2. Escolher WhatsApp, escrever o número e registar.
  3. Ler estado, visibilidade e autorização.
  4. Na janela privada, sem login, abrir a ficha pública da Cebola e carregar em Ver contactos.
- **Resultado esperado:** O contacto fica Activo, Privado e «Sem autorização vigente». O aviso de registo diz que registar não autoriza a divulgação. Na ficha pública o número não aparece. O email inicial do tomate, noutro actor, não é alterado por este caso.
- **Evidência:** `CT-20-01.png` da ficha privada do contacto. `CT-20-02.png` da consulta pública sem esse número.
- **Resultado observado:** O contacto fica Activo, Privado e «Sem autorização vigente». Na ficha pública o número não aparece.
- **Classificação:** Aprovado.
- **Observações:**

## CT-21 — Autorização e divulgação

- **Objectivo:** Autorizar o contacto e vê-lo na oferta pública elegível.
- **Requisitos e casos de uso:** RF-05, RF-10, RB-07. UC-07.
- **Prioridade:** Alta.
- **Pré-condições:** CT-20. Oferta da Cebola ainda publicada.
- **Conta:** Produtor na janela normal. Visitante na janela privada.
- **Dados:** O mesmo WhatsApp `+99955501901`. Finalidade apresentada no formulário: Descoberta comercial de ofertas. Aviso `v1`.
- **Passos:**
  1. Na ficha do contacto, ler o valor actual e o aviso.
  2. Marcar «Confirmo a divulgação deste contacto, com o aviso apresentado.»
  3. Carregar em Autorizar divulgação.
  4. Na janela privada, reabrir a ficha pública da Cebola e carregar em Ver contactos. Se a página já estava aberta, o resultado antigo só muda com esta nova consulta.
- **Resultado esperado:** A ficha privada passa a «Divulgação autorizada» e a visibilidade deixa de ser só privada. O histórico tem uma linha Vigente, finalidade Descoberta comercial de ofertas e aviso v1. A consulta pública mostra o canal WhatsApp e o valor `+99955501901`. Não mostra o telefone privado da cooperativa.
- **Evidência:** `CT-21-01.png` da autorização vigente. `CT-21-02.png` do contacto na ficha pública.
- **Resultado observado:** A ficha privada passa a «Divulgação autorizada» e a visibilidade deixa de ser só privada. A consulta pública mostra o canal WhatsApp e o valor `+99955501901`.
- **Classificação:** Aprovado.
- **Observações:** Reconciliação I9.3. CT-21-01.png mostra o WhatsApp da Banca, estado Activo, visibilidade pública e revisão 1. CT-21-02.png mostra o mesmo número `+99955501901` na oferta pública da cebola. Estas imagens não mostram o histórico da autorização, a finalidade nem a versão do aviso. Esses elementos aparecem depois, em CT-22-01.png. A frase sobre teclado que está na célula do XLSX deste caso pertence ao CT-29 e não a esta observação.

## CT-22 — Revogação e ocultação

- **Objectivo:** Revogar a autorização e confirmar que a consulta seguinte deixa de mostrar o contacto.
- **Requisitos e casos de uso:** RF-10, RB-07, RNF-06 no que a ocultação operacional cobre. UC-07.
- **Prioridade:** Alta.
- **Pré-condições:** CT-21.
- **Conta:** Produtor e, na janela privada, visitante.
- **Dados:** O WhatsApp do CT-20.
- **Passos:**
  1. Marcar «Confirmo a revogação desta autorização.»
  2. Carregar em Revogar autorização.
  3. Ler o histórico.
  4. Na janela privada, carregar outra vez em Ver contactos na ficha da Cebola.
- **Resultado esperado:** A autorização vigente desaparece. O histórico mostra Revogada e o motivo «Revogação manual». A visibilidade volta a Privado. A consulta pública nova não mostra `+99955501901`. O histórico não recupera um valor antigo diferente, porque o valor não foi alterado. A revogação não apaga cópias feitas fora da plataforma. Este caso não fecha RNF-06 nem Q-06.
- **Evidência:** `CT-22-01.png` do histórico com o motivo. `CT-22-02.png` da consulta pública sem o número.
- **Resultado observado:** A autorização vigente desaparece. O histórico mostra Revogada e o motivo «Revogação manual». A visibilidade volta a Privado. A consulta pública nova não mostra `+99955501901`.
- **Classificação:** Aprovado.
- **Observações:**

## CT-23 — Invalidação da autorização após alteração do contacto

- **Objectivo:** Ver que uma alteração efectiva do valor revoga a autorização, e que repetir o mesmo valor não a revoga.
- **Requisitos e casos de uso:** RF-10, RB-07. UC-07.
- **Prioridade:** Alta.
- **Pré-condições:** CT-14. Usar um contacto novo, não o do CT-22.
- **Conta:** Produtor e visitante na janela privada.
- **Dados:** Canal Email. Valor inicial `contacto.verificacao@avaliacao.example`. Repetição equivalente: o mesmo email. Valor novo `contacto.alterado@avaliacao.example`.
- **Passos:**
  1. Registar o email inicial na Banca.
  2. Autorizar a divulgação, com a caixa de confirmação, como no CT-21.
  3. Na janela privada, confirmar que Ver contactos na Cebola mostra esse email.
  4. Em Corrigir contacto, guardar outra vez o mesmo email, sem mudar o canal.
  5. Confirmar que a autorização continua vigente.
  6. Alterar o valor para `contacto.alterado@avaliacao.example` e guardar.
  7. Ler o histórico e repetir Ver contactos na janela privada.
- **Resultado esperado:** O passo 4 mantém «Divulgação autorizada». O aviso do formulário diz que uma alteração equivalente, depois da normalização, preserva a autorização. O passo 6 deixa o contacto «Sem autorização vigente». O histórico da autorização anterior fica Revogada com o motivo «Alteração do contacto». O histórico não mostra o valor antigo. A consulta pública não mostra o email antigo nem o novo, até haver uma autorização nova. Não autorizar de novo. Este caso termina com o contacto oculto.
- **Evidência:** `CT-23-01.png` do histórico com «Alteração do contacto». `CT-23-02.png` da consulta pública sem esses emails.
- **Resultado observado:** O passo 4 mantém «Divulgação autorizada». O aviso do formulário diz que uma alteração equivalente, depois da normalização, preserva a autorização. O passo 6 deixa o contacto «Sem autorização vigente». O histórico da autorização anterior fica Revogada com o motivo «Alteração do contacto». O histórico não mostra o valor antigo. A consulta pública não mostra o email antigo nem o novo, até haver uma autorização nova.
- **Classificação:** Aprovado.
- **Observações:**

## CT-24 — Suspensão e republicação

- **Objectivo:** Tirar a Cebola da consulta pública e voltar a publicá-la.
- **Requisitos e casos de uso:** RF-03, RF-07, RB-06. UC-05, UC-06.
- **Prioridade:** Alta.
- **Pré-condições:** CT-14. A Cebola está Publicada. Deixar este caso com a oferta outra vez publicada.
- **Conta:** Produtor na janela normal. Visitante na janela privada.
- **Dados:** A oferta da Cebola.
- **Passos:**
  1. Na ficha privada, carregar em Suspender.
  2. Na janela privada, pesquisar `Cebola de verificação`.
  3. Voltar à ficha privada e carregar em Republicar.
  4. Pesquisar outra vez na janela privada.
- **Resultado esperado:** O passo 1 muda o distintivo para Suspensa e o botão passa a Republicar. O passo 2 não mostra a Cebola. O passo 3 volta a Publicada. O passo 4 mostra a Cebola outra vez, Disponível, com o preço vigente. O Tomate mantém-se na lista quando os filtros estão limpos.
- **Evidência:** `CT-24-01.png` do estado Suspensa. `CT-24-02.png` da pesquisa sem a Cebola. Uma captura depois de republicar chega se o tempo apertar, desde que a observação diga que a lista voltou a mostrá-la.
- **Resultado observado:** O passo 1 muda o distintivo para Suspensa e o botão passa a Republicar. O passo 2 não mostra a Cebola. O passo 3 volta a Publicada. O passo 4 mostra a Cebola outra vez, Disponível, com o preço vigente. O Tomate mantém-se na lista quando os filtros estão limpos.
- **Classificação:** Aprovado.
- **Observações:** Lista voltou a mostrar a cebola, depois da republicação.

## CT-25 — Retirada definitiva

- **Objectivo:** Retirar uma oferta criada para esse efeito e confirmar que deixa de ser editável e deixa de ser pública.
- **Requisitos e casos de uso:** RF-03, RB-06. UC-05.
- **Prioridade:** Alta.
- **Pré-condições:** CT-24 concluído com a Cebola outra vez publicada. Não retirar a Cebola nem o Tomate.
- **Conta:** Produtor e visitante.
- **Dados:** Produto `Couve de retirada`. Descrição `Produto sintético usado só para a retirada definitiva.` Categoria `hortícola-retirada`. Oferta: preço `10.00`, moeda `MZN`, quantidade `1`, unidade `kg`, disponibilidade Disponível, condições `Sem transporte.`
- **Passos:**
  1. Na Banca, registar o produto sem fotografia.
  2. Registar a oferta com os valores acima e publicá-la.
  3. Na janela privada, confirmar que a pesquisa `Couve de retirada` encontra a oferta.
  4. Na ficha privada, carregar em Retirar oferta e depois em Confirmar retirada.
  5. Repetir a pesquisa pública.
  6. Tentar encontrar Guardar oferta, Suspender ou Republicar.
- **Resultado esperado:** Antes da retirada a oferta está Publicada e a pesquisa encontra-a. Depois, o distintivo é Retirada e lê-se «A retirada é definitiva. A oferta fica só em consulta.» Não há Guardar oferta, Suspender nem Republicar. A pesquisa pública deixa de a encontrar. A Cebola continua publicada.
- **Evidência:** `CT-25-01.png` da oferta retirada. `CT-25-02.png` da pesquisa pública sem a couve.
- **Resultado observado:** Antes da retirada a oferta está Publicada e a pesquisa encontra-a. Depois, o distintivo é Retirada e lê-se «A retirada é definitiva. A oferta fica só em consulta.» Não há Guardar oferta, Suspender nem Republicar. A pesquisa pública deixa de a encontrar.
- **Classificação:** Aprovado.
- **Observações:**

## CT-26 — Arquivamento de produto

- **Objectivo:** Arquivar um produto que tem uma oferta publicada, sem apagar a oferta.
- **Requisitos e casos de uso:** RF-02. UC-04.
- **Prioridade:** Alta.
- **Pré-condições:** CT-24. Não arquivar a Cebola, o Tomate nem o Feijão. A couve do CT-25 pode já estar retirada; não é este produto.
- **Conta:** Produtor.
- **Dados:** Produto `Milho de arquivo`. Descrição `Produto sintético usado só para o arquivo.` Categoria `cereal-arquivo`. Oferta: preço `30.00`, moeda `MZN`, quantidade `2`, unidade `kg`, disponibilidade Disponível, condições `Sem transporte.`
- **Passos:**
  1. Registar o produto na Banca, sem fotografia.
  2. Criar a oferta com os valores acima e publicá-la.
  3. Abrir o produto, carregar em Arquivar produto e depois em Confirmar arquivo.
  4. Abrir de novo a oferta do milho.
- **Resultado esperado:** O produto fica com o distintivo Arquivado. Não há Criar oferta nessa ficha. O texto do arquivo diz que o estado não volta a activo. A oferta continua na lista da Banca, com o estado Publicada. Na ficha da oferta lê-se que o produto está arquivado, que a oferta mantém o estado actual e que a pesquisa pública futura a exclui. Copiar o endereço desta oferta para o CT-27.
- **Evidência:** `CT-26-01.png` do produto arquivado. `CT-26-02.png` do aviso na oferta ainda publicada.
- **Resultado observado:** O produto fica com o distintivo Arquivado. Não há Criar oferta nessa ficha. O texto do arquivo diz que o estado não volta a activo. A oferta continua na lista da Banca, com o estado Publicada. Na ficha da oferta lê-se que o produto está arquivado, que a oferta mantém o estado actual e que a pesquisa pública futura a exclui.
- **Classificação:** Aprovado.
- **Observações:**

## CT-27 — Restrições associadas a produto arquivado

- **Objectivo:** Confirmar a ocultação pública, a recusa de republicação e a possibilidade de suspender e retirar.
- **Requisitos e casos de uso:** RF-02, RF-03, RF-07, RB-02, RB-06. UC-04, UC-05, UC-06.
- **Prioridade:** Alta.
- **Pré-condições:** CT-26, oferta do milho ainda Publicada e produto Arquivado.
- **Conta:** Produtor e visitante.
- **Dados:** A oferta do Milho de arquivo.
- **Passos:**
  1. Na janela privada, pesquisar `Milho de arquivo`.
  2. Na Banca, abrir Registar oferta e ver se o Milho está na lista de produtos.
  3. Na ficha da oferta, carregar em Suspender.
  4. Carregar em Republicar.
  5. Carregar em Retirar oferta e Confirmar retirada.
- **Resultado esperado:** A pesquisa pública não mostra o milho, mesmo tendo estado publicado. O selector de produto novo não inclui o milho; a Cebola continua seleccionável. Suspender muda o estado para Suspensa. Republicar não o devolve a Publicada e mostra «O produto está arquivado.» O botão Republicar pode continuar visível; o que decide o caso é o estado, que permanece Suspensa. A retirada conclui em Retirada, sem Guardar oferta. A Cebola não é arquivada nem retirada neste caso.
- **Evidência:** `CT-27-01.png` da pesquisa sem o milho. `CT-27-02.png` da republicação recusada, com o estado Suspensa. `CT-27-03.png` da retirada, se o passo 5 correr.
- **Resultado observado:** A pesquisa pública não mostra o milho, mesmo tendo estado publicado. O selector de produto novo não inclui o milho; Suspender muda o estado para Suspensa. Republicar não o devolve a Publicada e mostra «O produto está arquivado.» O botão Republicar pode continuar visível; o que decide o caso é o estado, que permanece Suspensa. A retirada conclui em Retirada, sem Guardar oferta.
- **Classificação:** Aprovado.
- **Observações:**

## CT-28 — Logout

- **Objectivo:** Terminar a sessão do produtor neste browser e confirmar que a área privada deixa de abrir.
- **Requisitos e casos de uso:** RF-08, RNF-03. UC-01.
- **Prioridade:** Alta.
- **Pré-condições:** CT-03. Executar depois dos casos que usam a janela do produtor, isto é, depois do CT-27. A janela privada do visitante não substitui este caso.
- **Conta:** Produtor, na janela normal.
- **Dados:** Nenhum valor novo.
- **Passos:**
  1. Carregar em Terminar sessão.
  2. Abrir http://127.0.0.1:3020/inicio.
  3. Abrir http://127.0.0.1:3020/ofertas.
- **Resultado esperado:** O passo 1 vai a `/login?motivo=terminada` e mostra «Sessão terminada neste browser.» O passo 2 redirecciona para o login. O passo 3 continua a abrir a pesquisa pública. Não se pede prova de que o JWT foi revogado: terminar a sessão apaga o cookie e o token deixa de ser usado pela interface. Esse limite está aceite no RNF-03 e não reprova o caso.
- **Evidência:** `CT-28-01.png` da mensagem de sessão terminada.
- **Resultado observado:**O passo 1 vai a `/login?motivo=terminada` e mostra «Sessão terminada neste browser.» O passo 2 redirecciona para o login. O passo 3 continua a abrir a pesquisa pública.
- **Classificação:** Aprovado.
- **Observações:**

## CT-29 — Responsividade e utilização por teclado

- **Objectivo:** Percorrer a pesquisa pública e o login com teclado, a 360 px e a 1280 px.
- **Requisitos e casos de uso:** RNF-01, RNF-02.
- **Prioridade:** Média.
- **Pré-condições:** Interface no ar. Pode correr depois do CT-28, sem sessão. Não substitui os testes Playwright do I8.3. Não é um ensaio de usabilidade com utilizadores.
- **Conta:** Nenhuma.
- **Dados:** Larguras 360 px e 1280 px. Zoom do navegador a 100%.
- **Passos:**
  1. Em http://127.0.0.1:3020/ofertas, com a janela a cerca de 1280 px de largura, percorrer com Tab: Nome ou descrição do produto, Categoria, Localização, Pesquisar. Voltar um campo com Shift+Tab.
  2. Activar a emulação de dispositivo do navegador, ou estreitar a janela, até 360 px de largura. Recarregar `/ofertas` e `/login`. Confirmar que o título, os campos e o botão principal cabem e se conseguem accionar.
  3. Repor cerca de 1280 px. Em `/login`, percorrer com Tab o email, a palavra-passe e Entrar. Não preencher a palavra-passe. Carregar em Entrar com os campos vazios, pelo teclado, se o foco estiver no botão.
- **Resultado esperado:** A ordem do Tab segue os controlos visíveis, sem ficar presa. O foco percebe-se. A 360 px e a 1280 px a pesquisa e o login usam-se sem cortar o botão principal. O envio vazio do login é retido pelo próprio formulário, porque os campos são obrigatórios, ou mostra um erro claro. Não se exige conformidade WCAG. A evidência normativa destas larguras continua a ser a suite Playwright. Este caso regista a observação do estudante.
- **Evidência:** `CT-29-01.png` a 1280 px em `/ofertas`. `CT-29-02.png` a 360 px em `/login` ou em `/ofertas`. Não capturar uma palavra-passe preenchida.
- **Resultado observado:** Responsividade verificada. Confirmação expressa do estudante, sem nova execução: navegação por teclado, foco dos controlos, validação do formulário vazio e responsividade. As capturas mostram a largura 360 px no emulador, definido como 360 por 1280. Não mostram, por si, o percurso do Tab nem uma mensagem de formulário vazio.
- **Classificação:** Aprovado.
- **Observações:**

## CT-30 — Persistência após reinício controlado

- **Objectivo:** Confirmar que os dados da sessão sobrevivem a parar e voltar a subir os serviços de avaliação.
- **Requisitos e casos de uso:** RNF-04, no que a persistência do volume demonstra. Complementa RF-03 e RF-07.
- **Prioridade:** Média.
- **Pré-condições:** CT-24 com a Cebola publicada, CT-25 com a couve retirada, CT-27 com o milho retirado depois do arquivo. Docker Desktop a correr. Executar na raiz do repositório.
- **Conta:** Nenhuma durante o reinício. Depois, o produtor, para reler a Banca.
- **Dados:** Comandos abaixo. Não usar `repor`.
- **Passos:**
  1. Anotar que a pesquisa pública ainda mostra «Cebola de verificação» e «Tomate de demonstração».
  2. Na raiz do repositório, executar `powershell -NoProfile -File scripts\avaliacao.ps1 parar`.
  3. Executar `powershell -NoProfile -File scripts\avaliacao.ps1 subir`.
  4. Abrir http://127.0.0.1:8020/health.
  5. Executar `powershell -NoProfile -File scripts\avaliacao.ps1 contagens`.
  6. Entrar como produtor e abrir a Banca, a Cebola e a oferta da Cebola.
  7. Numa janela sem sessão, abrir `/ofertas` e pesquisar `Cebola de verificação`.
- **Resultado esperado:** `parar` indica que o volume `kaivita-avaliacao-pgdata` se mantém. `subir` termina com a API saudável e Alembic `0008_offer_status_events`. `/health` responde `status` ok e `database` up. As contagens são superiores ao conjunto inicial, porque a sessão criou a Banca, produtos, ofertas e contactos: mais do que 2 actores, mais do que 2 produtos e mais do que 2 ofertas, com os mesmos 3 utilizadores se não tiver sido criada outra conta. A oferta da Cebola continua Publicada com o preço vigente. A pesquisa pública volta a mostrá-la. A couve retirada e o milho arquivado não reaparecem como ofertas elegíveis. A base de desenvolvimento não entra nestes comandos.
- **Evidência:** `CT-30-01.png` ou a transcrição do `/health` e da linha `contagens`, colada na observação, sem segredos. `CT-30-02.png` da Cebola publicada depois do reinício.
- **Resultado observado:** `parar` indica que o volume `kaivita-avaliacao-pgdata` se mantém. `subir` termina com a API saudável e Alembic `0008_offer_status_events`. `/health` responde `status` ok e `database` up. As contagens são superiores ao conjunto inicial, porque a sessão criou a Banca, produtos, ofertas e contactos: mais do que 2 actores, mais do que 2 produtos e mais do que 2 ofertas, com os mesmos 3 utilizadores. A pesquisa pública volta a mostrá-la.
- **Classificação:** Aprovado.
- **Observações:** Reconciliação I9.3, transcrita de CT-30-01.png: projecto `kaivita-avaliacao`, volume `kaivita-avaliacao-pgdata`, base `kaivita_avaliacao`, portas 5436, 8020 e 3020, mensagem «api saudavel em 8020», Alembic `0008_offer_status_events`, contagens `users=3 actors=3 products=5 offers=5 contacts=5 authorizations=4 events=9`. CT-30-02.png mostra Couve de retirada, Retirada, 10 MZN e 1 kg; Milho de arquivo, Retirada, 30 MZN e 2 kg; Cebola de verificação, Publicada, 75.5 MZN e 4 kg. As contagens iniciais da preparação do I9 eram 3 contas, 2 actores, 2 produtos, 2 ofertas, 2 contactos, 1 autorização e 1 evento. As contagens imediatamente anteriores ao `parar` não estão documentadas. O corpo JSON de `/health` não aparece na captura; a frase do estudante fica como registo escrito e a captura mostra a API declarada saudável pelo script.
