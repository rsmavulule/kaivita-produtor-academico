# 10. Resultados e limitações

## 10.1. O que foi demonstrado

Resultado funcional, no código da tag `v1.0.0`: uma conta representa um actor, o actor acumula papéis, o produtor com gestão regista produtos e ofertas, o visitante pesquisa ofertas elegíveis, e o contacto só aparece com autorização vigente. O ciclo da oferta distingue rascunho, publicada, suspensa e retirada. A retirada não volta atrás. A republicação revalida a oferta suspensa.

Resultado de verificação automatizada, reportado no I8.3 e não repetido aqui: 280 testes de backend e 68 de ponta a ponta, duas vezes cada, sem falhas na sequência que o relatório conta. Total 348. Isto não é cobertura de código.

Resultado de verificação manual, registado pelo estudante no I9: 30 de 30 casos aprovados, 22 de prioridade alta e 8 de prioridade média. Parecer: aprovado com limitações.

Conformidade com a especificação: 26 de 27 requisitos numerados da SRS v1.1, 96,3%. Os oito casos de uso estão validados tecnicamente. RNF-06 permanece parcial. Q-06 permanece parcialmente aberta e fora dessa fracção.

## 10.2. O que não foi demonstrado

Não há evidência, neste repositório, de aumento de vendas, redução de perdas, melhoria de rendimento ou aceitação pelos produtores e compradores. Esses efeitos não foram medidos. A verificação pelo estudante é a evidência funcional adoptada para o âmbito académico, por orientação do autor registada no relatório do I9. A avaliação com as pessoas entrevistadas na fase exploratória e com potenciais compradores é recomendação de trabalho futuro, não condição da aceitação já emitida.

## 10.3. Limitações que o texto deve conservar

Técnicas, já escritas no I8.4 e no I9:

- RNF-06 parcial: projecção mínima e revogação sim; calendário de retenção para dados reais, não.
- Texto livre e fotografias podem conter dados pessoais. A aplicação avisa e não os detecta.
- A fotografia é um URL externo. A declaração é do representante. A licença do ficheiro da cebola de verificação não ficou confirmada como Unsplash. A do tomate de demonstração também não está confirmada.
- A ficha pública pode responder HTTP 200 com «Oferta não encontrada.», enquanto a API responde 404.
- Terminar a sessão apaga o cookie e não revoga o JWT.
- Subsiste uma corrida possível entre a revogação da representação e uma escrita já iniciada.
- O desempenho medido é de um cliente, em condições limitadas, sem limiar aprovado.
- O Compose local não usa TLS.
- Não houve implantação nem validação em produção.
- O papel de produtor não é um `CHECK` da base.
- Uma autorização cobre um contacto de cada vez.

Metodológicas:

- Não foi aplicada, com evidência documental, uma metodologia formal integral.
- A verificação manual tem um único executor, o autor.
- Várias frases do estudante não estão legíveis na captura correspondente. A classificação não foi alterada, e a lacuna ficou escrita.
- Vinte capturas não podem ser publicadas. A figura da monografia não as substitui por uma imagem nova.
- O `README.md` da tag está atrás do código.

Trabalho futuro, sem reabrir a aceitação: avaliação com produtores entrevistados e potenciais compradores; calendário de retenção se houver dados reais; confirmação da licença de cada fotografia antes de a reproduzir; actualização dos diagramas nas divergências de prioridade alta; eventual revogação do JWT se o âmbito deixar de ser o do protótipo.
