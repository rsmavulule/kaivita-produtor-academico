# Plano de verificação funcional — I9

Preparação dos instrumentos para a verificação manual e a aceitação
funcional do protótipo pelo estudante. Os casos não foram executados.
Não há resultados, participantes, observações de uso nem capturas desta
verificação.

Esta verificação não é uma avaliação de usabilidade nem uma validação
empírica com produtores ou compradores. A monografia pode recomendá-la
como trabalho futuro. Não é condição de submissão ou de defesa, por
decisão do autor e face às exigências académicas da USTM.

## 1. Baseline

| Elemento | Valor confirmado nesta preparação |
| --- | --- |
| Release Candidate | `v1.0.0-rc.1` |
| HEAD de `main` | `87cc24f9d0eabbc176d939618f58c14310f6fc75` |
| Mensagem | `chore(i8.4): prepare isolated academic release candidate` |
| Tag | anotada; o objecto da tag é `de3abdb256e04abc2fbf3ded819e1f3956b084b4` e aponta para o HEAD acima |
| Remoto | `main` coincide com `origin/main` |
| Alembic | `0008_offer_status_events` |
| Testes herdados do I8.3 | 280 de backend e 68 Playwright, total 348, não repetidos |
| Requisitos | 26 validados e RNF-06 parcial |
| Casos de uso | UC-01 a UC-08 validados tecnicamente no I8.4 |
| Q-06 | parcialmente aberta, fora dos 27 requisitos |

O I8.4 não repetiu as suites porque não alterou código de produção,
testes nem a configuração medida por esses 348 testes. O I9 também não
as repete e não as corre contra a base de avaliação.

## 2. Git no momento da preparação

À data de 27 de Novembro de 2026, antes de criar esta pasta:

- ramo `main`, sem commits por fazer nos ficheiros já versionados;
- ficheiros ainda não versionados, anteriores a este incremento: `_srs_extract.txt` e `docs/srs/`;
- a SRS e os diagramas não foram modificados;
- não houve commit, push nem tag neste incremento.

Os ficheiros desta pasta ficam por versionar até o autor o decidir.

## 3. Fontes usadas

- SRS v1.1, pelo texto em `docs/srs/Kaivita-produtor-SRSv1.1.docx` e pela extracção já existente `_srs_extract.txt`. Secções 5, 6, 7, 8 e 10.
- Diagramas em `docs/srs/diagramas`, lidos através da reconciliação `docs/evidencias/I8.4/reconciliacao-uml.md`. Não foram editados.
- `docs/evidencias/I8.4/matriz-rastreabilidade-final.md`
- `docs/evidencias/I8.4/matriz-casos-de-uso-final.md`
- Código do protótipo académico: interface Next.js, API e regras de oferta, produto, contacto e autorização.
- Evidências I8.3 em `docs/evidencias/I8.3/`.
- `docs/evidencias/I8.4/guia-operacional.md`, `ambiente-avaliacao.md`, `dados-iniciais.md`, `limitacoes-finais.md` e `release-notes.md`.
- Estado lido na base `kaivita_avaliacao` e em `avaliacao-backups/estado.json`.

Não foi consultado código do projecto comercial.

## 4. O que o estudante faz

1. Percorre os casos de `casos-de-teste.md` pela ordem do identificador.
2. Usa a interface em http://127.0.0.1:3020.
3. Regista o que observou em `registo-resultados.csv`.
4. Recolhe as capturas indicadas em cada caso.
5. Abre um incidente em `registo-incidentes.md` quando o resultado divergir do esperado ou ficar bloqueado.
6. Só depois preenche `modelo-relatorio-final.md`.

O agente não executa estes casos no lugar do estudante.

## 5. Ambiente

Confirmado em 27 de Novembro de 2026, sem reposição e sem escrita de
dados de negócio:

| Peça | Estado |
| --- | --- |
| Projecto Compose | `kaivita-avaliacao` |
| Contentores | `db`, `api` e `web` saudáveis |
| Interface | http://127.0.0.1:3020/login respondeu HTTP 200 |
| API | http://127.0.0.1:8020/health com `status=ok` e `database=up` |
| Base | `kaivita_avaliacao` |
| Volume | `kaivita-avaliacao-pgdata` |
| Alembic | `0008_offer_status_events` |
| Contagens | `users=3 actors=2 products=2 offers=2 contacts=2 authorizations=1 events=1` |

Estas contagens são o conjunto inicial descrito em
`docs/evidencias/I8.4/dados-iniciais.md`. O comando `verificar` do I8.4,
que acrescenta uma oferta retirada e um contacto revogado, não está
reflectido neste volume. Não foi executado `repor`.

Identificadores lidos em `avaliacao-backups/estado.json`. Valem enquanto
este volume não for recriado:

| Recurso | Identificador |
| --- | --- |
| Actor «Cooperativa Sintética da Avaliação» | `907c82e0-724a-4bd2-a090-c3d58789b996` |
| Produto «Tomate de demonstração» | `17c34078-6754-493a-aeb8-ae68f940fb43` |
| Produto «Feijão de demonstração» | `8c13df5b-ceb4-4a8a-b9d4-08dd9890c962` |
| Oferta publicada do tomate | `0509a7c7-1c0b-4c57-aa60-dc963d210b53` |
| Oferta em rascunho do feijão | `83ae58be-0567-461e-bb0f-81d67edff136` |

O estudante navega pelos nomes. Os identificadores servem para confirmar
que está no volume certo, se precisar de comparar um endereço.

Contas, sem palavras-passe:

| Conta | Email | Representação | Actor que já existe |
| --- | --- | --- | --- |
| Produtor | `produtor@avaliacao.example` | Gestão (`manage`) | Cooperativa Sintética da Avaliação, papel Produtor |
| Comprador | `comprador@avaliacao.example` | Gestão (`manage`) | Comprador Sintético da Avaliação, papel Comprador |
| Consulta | `consulta@avaliacao.example` | Leitura (`read`) | A mesma cooperativa. Não a altera. |

As palavras-passe estão só em `.env.avaliacao`, nas variáveis
`AVALIACAO_PASSWORD_PRODUTOR`, `AVALIACAO_PASSWORD_COMPRADOR` e
`AVALIACAO_PASSWORD_CONSULTA`. Na preparação confirmou-se que as três
existem e não estão vazias. Os valores não foram copiados para aqui.
O ficheiro está no `.gitignore`.

Procedimento do autor: abrir `.env.avaliacao` no editor local, ler a
variável da conta que vai usar e escrevê-la no formulário de entrada.
Não a copiar para Markdown, CSV, captura, commit ou monografia.

## 6. Conjunto que os casos precisam de encontrar

Deixar estes registos como estão. Servem de controlo.

- Cooperativa com localização «Localidade fictícia de demonstração» e área «Área sintética de demonstração».
- Tomate activo, categoria hortícola, oferta publicada a 120.00 MZN, 10 kg, disponível, condições «Recolha na localidade fictícia. Não inclui transporte.»
- Feijão activo, sem fotografia, oferta em rascunho incompleto, fora da pesquisa pública.
- Telefone `+99955501001`, privado, sem autorização.
- Email `contacto.sintetico@avaliacao.example`, autorização vigente de finalidade `commercial_discovery` e aviso `v1`.
- Comprador sem ofertas.

Os casos novos criam a «Banca Sintética do Estudante» e os produtos
Cebola, Couve e Milho. A retirada e o arquivo incidem nesses registos,
não no tomate nem no feijão.

## 7. Fotografia de demonstração

A referência já gravada no tomate é
`https://upload.wikimedia.org/wikipedia/commons/8/89/Tomato_je.jpg`
(`Tomato_je.jpg` no Wikimedia Commons). Não é fotografia de produtor
nem material da FACIM. A licença não ficou confirmada nas evidências do
I8.4. Não a apresentar na monografia como fotografia de direitos
verificados.

O caso CT-11 pede um endereço HTTPS cujo direito o autor tenha
confirmado, ou uma fotografia própria alojada em HTTPS. Se esse
endereço não existir, CT-11 fica bloqueado na parte da declaração e a
sessão continua sem fotografia nova. Não se altera o código para
resolver a licença.

## 8. Casos

São 30. A ordem do identificador é a ordem de execução. O detalhe está
em `casos-de-teste.md` e o modo de os correr em `guia-execucao-estudante.md`.

| Domínio | Casos | Quantidade |
| --- | --- | ---: |
| A. Autenticação e sessão | CT-01, CT-02, CT-03, CT-28 | 4 |
| B. Actores e representação | CT-04, CT-05, CT-06, CT-07, CT-08 | 5 |
| C. Produtos | CT-09, CT-10, CT-11, CT-26 | 4 |
| D. Ofertas | CT-12, CT-13, CT-14, CT-15, CT-24, CT-25, CT-27 | 7 |
| E. Descoberta pública | CT-16, CT-17, CT-18, CT-19 | 4 |
| F. Contactos comerciais | CT-20, CT-21, CT-22, CT-23 | 4 |
| G. Qualidade e persistência | CT-29, CT-30 | 2 |
| Total | | 30 |

Prioridade alta: CT-01, CT-02, CT-03, CT-04, CT-07, CT-08, CT-09, CT-12,
CT-13, CT-14, CT-16, CT-18, CT-19, CT-20, CT-21, CT-22, CT-23, CT-24,
CT-25, CT-26, CT-27, CT-28.

Prioridade média: CT-05, CT-06, CT-10, CT-11, CT-15, CT-17, CT-29, CT-30.

## 9. Duração

Estimativa para uma pessoa que já leu o guia e tem o ambiente no ar:
4 horas e 30 minutos a 5 horas, incluindo notas e duas ou três capturas
por caso. O reinício do CT-30 cabe nesse intervalo porque as imagens
Docker já existem.

Uma pausa é segura depois do CT-19. Não executar `repor` nessa pausa.
Não são precisas duas sessões. Se as notas forem muito desenvolvidas, o
limite realista é 5 horas, não um segundo dia.

## 10. Evidência que continua automatizada

O estudante não volta a provar, pela interface, o hash Argon2id, a
revogação do JWT, as chaves estrangeiras, os eventos de oferta sem
painel, o isolamento por `INSERT` directo nem a suite RNF-05. Essa
evidência permanece em `docs/evidencias/I8.3/`. A matriz indica o que
fica desse lado.

RNF-06 permanece parcial. Q-06 permanece parcialmente aberta. Os casos
de contacto mostram a ocultação operacional. Não fecham o calendário de
retenção da secção 10 da SRS.

## 11. Fora deste plano

Não se acrescentam funcionalidades. Não há registo público, recuperação
de palavra-passe, backoffice, encomendas, pagamentos nem frete. O caso
não pede essas ausências como falha. Registam-se só se um percurso
previsto falhar.

O soft 404 já conhecido — a API responde 404 e a página `/ofertas/[id]`
responde HTTP 200 com «Oferta não encontrada.» — observa-se no CT-19.
Se o texto aparecer, o caso pode ser aprovado e a limitação fica na
observação. Não é defeito bloqueador.
