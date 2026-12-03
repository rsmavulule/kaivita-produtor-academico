# Parecer de aceitação — I9.3

Candidato: `v1.0.0-rc.1`, commit `87cc24f9d0eabbc176d939618f58c14310f6fc75`.
Data do parecer: 2 de Dezembro de 2026.
Executor dos casos: o estudante autor. Sem participantes externos.

## Parecer

**Aprovado com limitações.**

A inspecção dos instrumentos e das 51 capturas não revelou contradição
material nem defeito bloqueador. As classificações registadas pelo
estudante mantêm-se: 30 casos executados, 30 aprovados, nenhum
reprovado, bloqueado ou por executar.

## Critérios

| Condição | Leitura |
| --- | --- |
| Casos aplicáveis executados | 30 de 30. |
| Casos de prioridade alta | 22, todos aprovados. |
| Casos de prioridade média | 8, todos aprovados. |
| Defeito bloqueador | Nenhum em aberto. O registo de incidentes funcionais está vazio. |
| Falhas e limitações escritas | Sim, na reconciliação, no inventário e neste parecer. |
| Rastreabilidade | Cada caso tem captura e linha no CSV. A matriz liga os requisitos. |
| Suites do I8.3 | Conservadas: 280 e 68. Não foram repetidas nem apontadas à base de avaliação. |
| RNF-06 | Permanece parcial. |
| Q-06 | Permanece parcialmente aberta e fora dos 27 requisitos. |
| Natureza da verificação | Verificação funcional do estudante. Não é avaliação de usabilidade nem validação com utilizadores finais. |

O fecho corresponde a «Aceite para demonstração académica» com as
limitações explicitadas. Não corresponde a uma versão comercial pronta
para produção.

## Limitações que acompanham o parecer

- RNF-06 e Q-06, como no I8.4.
- Texto livre e fotografias podem conter dados pessoais. A aplicação avisa e não os detecta.
- A fotografia da cebola está declarada na aplicação. A referência gravada é da Vecteezy, não a licença Unsplash indicada pelo estudante. A do tomate continua sem licença confirmada.
- Soft 404: a API respondeu 404 na captura. O código HTTP da página não foi medido.
- Terminar a sessão apaga o cookie. A revogação do JWT não foi o objecto do caso.
- A corrida residual de autorização não foi ensaiada.
- O desempenho continua o do I8.3, em condições limitadas.
- Não houve validação em produção.
- Não houve avaliação com os produtores entrevistados nem com potenciais compradores. Para o âmbito académico da monografia, a verificação do estudante é a que o autor considera suficiente nesta fase. A avaliação com esses participantes fica recomendada como trabalho futuro.

## Congelamento proposto

A tag proposta para o congelamento académico é `v1.0.0`, distinta de
uma versão comercial. Não foi criada. O commit, o push e a tag ficam
à espera de autorização expressa do autor.
