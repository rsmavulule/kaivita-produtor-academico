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
