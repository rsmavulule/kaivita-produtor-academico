# Relatório final — I9

Verificação funcional executada pelo estudante e consolidada no I9.3.
Não é uma avaliação de usabilidade nem uma validação empírica com
utilizadores finais. Não descreve satisfação, aceitação comercial nem
melhoria de escoamento.

## Identificação

- Candidato exercido: `v1.0.0-rc.1`
- Commit: `87cc24f9d0eabbc176d939618f58c14310f6fc75`
- Ambiente: http://127.0.0.1:3020 e http://127.0.0.1:8020, base `kaivita_avaliacao`
- Alembic: `0008_offer_status_events`
- Data visível nas capturas: 2 de Dezembro de 2026
- Executor: o estudante autor

## 1. Síntese

| Classificação | Quantidade |
| --- | ---: |
| Aprovado | 30 |
| Reprovado | 0 |
| Bloqueado | 0 |
| Não executado | 0 |

Taxa de aprovação registada: 100% dos 30 casos.

Parecer: **Aprovado com limitações.** Detalhe em `parecer-aceitacao.md`.

## 2. Verificação automatizada, herdada do I8.3

- Backend: 280 testes aprovados.
- End-to-end: 68 testes Playwright aprovados.
- Total: 348.
- Estas suites não foram repetidas no I9 e não foram executadas contra a base de avaliação.

## 3. Verificação manual

| Domínio | Casos | Aprovados |
| --- | ---: | ---: |
| A. Autenticação e sessão | 4 | 4 |
| B. Actores e representação | 5 | 5 |
| C. Produtos | 4 | 4 |
| D. Ofertas | 7 | 7 |
| E. Descoberta pública | 4 | 4 |
| F. Contactos comerciais | 4 | 4 |
| G. Qualidade e persistência | 2 | 2 |

Prioridade alta: 22 aprovados. Prioridade média: 8 aprovados.

Os percursos de entrada, isolamento, publicação, consulta pública,
contacto revogável, suspensão, retirada e arquivo ficaram aprovados no
registo do estudante. As capturas sustentam esses percursos, com as
lacunas de enquadramento descritas na reconciliação.

## 4. Conformidade normativa

| Grupo | Resultado |
| --- | --- |
| RF | 10/10 |
| RB | 10/10 |
| RNF | 6/7 |
| Total | 26/27, isto é 96,3% |
| Casos de uso | UC-01 a UC-08, validados tecnicamente e percorridos na verificação manual |

RNF-06 permanece parcial. Q-06 permanece parcialmente aberta e fora
do denominador. A verificação manual não os altera.

## 5. Esclarecimentos e desvios

- CT-04: o actor foi criado como Pessoa. O procedimento pedia Organização. Aprovado, com o desvio escrito.
- CT-07: o comprador não vê os actores que não representa. O formulário Novo actor continua presente. Conta, papel e representação não se confundem.
- CT-11: a declaração de direitos foi registada. A referência gravada é da Vecteezy, fotografia 10284156 de Sirawut Wisutipaitoon. Não se confirma a licença Unsplash para esse ficheiro.
- CT-18: os valores visíveis estão inventariados. A frase do estudante é mais curta do que a leitura das capturas.
- CT-19: a API respondeu 404 na captura CT-19-03.png. O código HTTP da página não foi medido.
- CT-21: as capturas mostram estado, visibilidade pública, revisão e o número público. Não mostram histórico, finalidade nem aviso. Esses elementos estão na captura do CT-22.
- CT-29: o estudante confirmou teclado, foco, formulário vazio e responsividade. As imagens mostram a largura 360 px.
- CT-30: as contagens finais na captura são 3, 3, 5, 5, 5, 4 e 9. As iniciais da preparação eram 3, 2, 2, 2, 2, 1 e 1. As contagens de imediatamente antes do reinício não estão documentadas.

## 6. Incidentes

Não há incidentes funcionais. O detalhe do que não entrou nessa tabela
está em `registo-incidentes.md`.

## 7. Ambiente no fim

CT-30-01.png, depois de subir os serviços de avaliação:

- projecto `kaivita-avaliacao`
- volume `kaivita-avaliacao-pgdata`
- base `kaivita_avaliacao`
- portas 5436, 8020 e 3020
- API saudável e Alembic `0008_offer_status_events`
- `users=3 actors=3 products=5 offers=5 contacts=5 authorizations=4 events=9`

Não foi usado `repor`. A base de desenvolvimento não entrou nestes comandos.

## 8. O que este relatório não afirma

- Não afirma que produtores ou compradores usaram o protótipo.
- Não afirma melhoria de escoamento, de perdas ou de acesso a mercado.
- Não promove RNF-06.
- Não declara a fotografia da cebola ao abrigo da licença Unsplash.
- Não declara direitos sobre `Tomato_je.jpg`.
- Não substitui a SRS nem os diagramas.

A avaliação com os produtores entrevistados e com potenciais compradores
fica recomendada como trabalho futuro. Para o âmbito académico desta
monografia, a orientação do autor é que a verificação pelo estudante é
suficiente nesta fase.
