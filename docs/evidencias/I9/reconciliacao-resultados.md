# Reconciliação dos resultados — I9.3

Comparação, em 2 de Dezembro de 2026, entre `casos-de-teste.md`,
`registo-resultados.xlsx` e o CSV. O XLSX foi lido por cópia, porque o
original estava aberto, e não foi modificado. O CSV que a preparação
tinha deixado por preencher já não estava no disco. O CSV agora gravado
segue os resultados do estudante e as correcções de referência abaixo.

## Totais

| Fonte | Casos | Aprovado | Reprovado | Bloqueado | Não executado |
| --- | ---: | ---: | ---: | ---: | ---: |
| Markdown, depois da execução | 30 | 30 | 0 | 0 | 0 |
| XLSX | 30 | 30 | 0 | 0 | 0 |
| CSV reconciliado | 30 | 30 | 0 | 0 | 0 |

Os identificadores coincidem. Nenhuma classificação foi alterada.

## Proveniência

- Resultado observado pelo estudante: o texto de `casos-de-teste.md` e as células do XLSX, salvo as excepções desta nota.
- Confirmação complementar do estudante: os esclarecimentos do I9.3, escritos nas observações marcadas «Reconciliação I9.3».
- Evidência visual: as 51 capturas, descritas em `inventario-capturas.md`.
- Evidência automatizada anterior: 280 testes de backend e 68 de Playwright, no I8.3. Não foram repetidos.
- Limitação documental: diferença entre o que o texto afirma e o que a captura mostra, sem reprovar o caso.

## Diferenças encontradas

O XLSX e o Markdown concordam na classificação e, quase sempre, na frase observada. As diferenças são estas.

| Ponto | Markdown | XLSX | CSV reconciliado |
| --- | --- | --- | --- |
| CT-01 evidências | `CT-01-01.png` e `CT-01-02.png` | os dois nomes com extensão | igual, com extensão |
| CT-13 evidências | `CT-13-02.png` | `T-13-02.png` | `CT-13-02.png`, que é o ficheiro existente |
| CT-19 evidências | o procedimento pedia duas | `CT-19-01.png` e `CT-19-02.png` | acrescenta `CT-19-03.png`, presente na pasta e ausente da célula |
| CT-21 resultado | divulgação e o número público | a mesma frase, mais a confirmação de teclado do CT-29 | a frase do Markdown. A frase do teclado fica no CT-29 |
| CT-29 resultado | confirmação de teclado, foco, formulário vazio e responsividade | só «Responsividade verificada.» | a confirmação expressa do Markdown |

Não foi encontrada, no Markdown nem no XLSX actual, uma referência `CT-01-02` sem extensão. O ficheiro no disco chama-se `CT-01-02.png`.

## Esclarecimentos incorporados

**CT-04.** O procedimento pedia Organização. O estudante escreveu que seleccionou Pessoa. A captura da lista confirma Pessoa, a localização, Gestão e a coexistência com a Cooperativa. A classificação permanece Aprovado. O procedimento planeado não foi reescrito.

**CT-07.** A lista do comprador mostra só o actor que representa, e o endereço da cooperativa responde «Actor não encontrado.» O formulário Novo actor está visível. A frase original «Comprador não cria» foi conservada na observação e não se lê como uma proibição global de criar actores. Conta, papel comercial e representação ficam distintos.

**CT-11.** A declaração ficou registada e o caso permanece Aprovado. A referência visível não é Unsplash. É a página Vecteezy da fotografia 10284156, «Fresh Onion isolated on white background», de Sirawut Wisutipaitoon, com o rótulo Free License. O acordo público da Vecteezy, consultado na consolidação, exige atribuição nessa licença gratuita. A licença Unsplash citada pelo estudante não fica associada a este ficheiro. A declaração da aplicação e a verificação da licença são coisas diferentes. A lacuna é documental.

**CT-18.** A frase do estudante é genérica. As capturas mostram os valores listados no relatório: 75.50 MZN e 4 kg na cebola, 120.00 MZN e 10 kg no tomate, com os actores, tipos, localizações, áreas, condições e fotografias. O contacto do tomate é o email sintético. A cebola, nesse momento, é descrita pelo estudante sem contacto comercial. CT-21-02.png mostra o WhatsApp mais tarde.

**CT-19.** O estudante escreveu «A API responde 404.» CT-19-03.png mostra essa resposta, com data 2 de Dezembro de 2026. CT-19-02.png mostra a mensagem na interface e não o código HTTP da página. Não se atribui HTTP 200 à página, porque essa medição não foi feita nas capturas.

**CT-21.** As duas capturas mostram o estado Activo, a visibilidade pública, a revisão 1 e o número público. Não mostram histórico, finalidade nem versão do aviso. Esses elementos estão em CT-22-01.png.

**CT-29.** O estudante confirmou teclado, foco, validação do formulário vazio e responsividade. Não se pede nova execução. As imagens mostram a largura 360 px. Não mostram o Tab nem a mensagem do formulário vazio.

**CT-30.** CT-30-01.png mostra o projecto, o volume, a base, as portas, a API saudável, o Alembic `0008_offer_status_events` e as contagens finais: 3 contas, 3 actores, 5 produtos, 5 ofertas, 5 contactos, 4 autorizações e 9 eventos. CT-30-02.png mostra a Couve retirada, o Milho retirado e a Cebola publicada. As contagens da preparação do I9 eram 3, 2, 2, 2, 2, 1 e 1. As contagens imediatamente anteriores ao reinício não estão documentadas e não foram substituídas por uma consulta nova à base.

## O que as capturas não fecham sozinhas

Não se inferiu um resultado para preencher estas lacunas. Ficam como limite da evidência visual, com o caso aprovado pelo registo do estudante:

- CT-05-01.png não mostra a área de actuação. CT-06-01.png e CT-18-01.png mostram-na.
- CT-13 não deixa legível, nos enquadramentos, «Preço inválido.» nem «Quantidade zero não pode estar disponível.» Mostra o rascunho, os valores inválidos escritos e a recusa de publicação.
- CT-16-01.png é uma pesquisa da Cebola, não a lista pública completa com o Tomate.
- CT-24 não tem captura da lista depois da republicação. A observação do estudante diz que a Cebola voltou.
- CT-27-01.png mostra o selector sem o Milho, não a pesquisa pública.
- CT-29 não tem um ecrã separado a 1280 px de largura nem a validação visual do formulário vazio.
- CT-30-01.png não contém o JSON de `/health`.

Nenhuma destas lacunas é um defeito bloqueador.
