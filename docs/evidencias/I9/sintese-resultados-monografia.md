# Síntese para a monografia — I9

Texto curto para o capítulo de verificação. Não substitui o relatório.

O protótipo académico `v1.0.0-rc.1` foi verificado de duas formas, ambas
no âmbito do trabalho de licenciatura e sem participantes externos.

A verificação automatizada, concluída no incremento anterior, aprovou
280 testes de backend e 68 testes de ponta a ponta, no total 348. Cobre
autenticação, papéis, representação, produtos, ofertas, pesquisa e
revogação de contactos.

A verificação manual foi executada pelo estudante sobre o ambiente
local de avaliação. Foram 30 casos, nos sete domínios do percurso:
sessão, actores, produtos, ofertas, descoberta pública, contactos e
persistência. Os 30 ficaram registados como aprovados. Vinte e dois
tinham prioridade alta e oito prioridade média.

Dos 27 requisitos numerados da SRS v1.1, 26 estão validados. São 10
requisitos funcionais, 10 regras de negócio e 6 dos 7 requisitos não
funcionais, o que corresponde a 96,3%. O requisito em falta, RNF-06,
permanece parcial: a ocultação do contacto funciona, e não há calendário
de retenção para dados reais. A questão Q-06, sobre prazos legais,
continua parcialmente aberta e não entra nessa fracção. Os oito casos
de uso da SRS foram percorridos.

Esta verificação não mede a satisfação de produtores ou compradores nem
permite concluir que o protótipo melhora o escoamento. Uma avaliação
com as pessoas entrevistadas na fase exploratória fica recomendada
como trabalho futuro. Para a defesa, a verificação do estudante é a
evidência funcional adoptada.

O parecer é aprovado com limitações. As principais são o carácter
parcial do RNF-06, a dependência de fotografias alojadas fora da
aplicação, o soft 404 da ficha pública e a ausência de implantação em
produção. A fotografia usada na cebola de verificação não deve ser
reproduzida na monografia sem a licença específica do ficheiro
efectivamente registado. A referência visível aponta para a Vecteezy,
não para o Unsplash.
