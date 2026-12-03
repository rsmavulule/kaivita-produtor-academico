# Modelo de relatório final — I9

O relatório preenchido na consolidação I9.3 está em `relatorio-final.md`.
Este ficheiro conserva o modelo anterior à execução.

Preencher só depois da execução manual. As secções abaixo estão vazias
de propósito. Não copiar para aqui resultados que não estejam no
`registo-resultados.csv`.

Este relatório, quando existir, documenta a verificação funcional feita
pelo estudante. Não documenta uma avaliação de usabilidade nem uma
validação com utilizadores finais.

## Identificação

- Candidato: `v1.0.0-rc.1`
- Commit: `87cc24f9d0eabbc176d939618f58c14310f6fc75`
- Ambiente: http://127.0.0.1:3020 e http://127.0.0.1:8020, base `kaivita_avaliacao`
- Data da execução:
- Duração real:
- Executor: o estudante autor. Sem participantes externos.

## 1. Síntese

Casos previstos: 30.

| Classificação | Quantidade |
| --- | ---: |
| Aprovado | |
| Reprovado | |
| Bloqueado | |
| Não executado | |

Frase de fecho, uma das três, conforme `criterios-aceitacao.md`:

- Aceite para demonstração académica.
- Aceite com reservas.
- Não aceite.

Decisão escolhida:

Razão, em poucas linhas, ligada aos casos altos:

## 2. Percursos

Dizer, com os identificadores, se cada percurso ficou aprovado.

- Entrada, credenciais inválidas, páginas privadas e saída: CT-01, CT-02, CT-03, CT-28.
- Actor novo, isolamento do comprador e leitura da consulta: CT-04, CT-07, CT-08.
- Produto, rascunho, recusa e publicação: CT-09, CT-12, CT-13, CT-14.
- Consulta sem sessão e ocultação do que não é elegível: CT-16, CT-18, CT-19, CT-24, CT-25, CT-27.
- Contacto privado, divulgação, revogação e alteração: CT-20, CT-21, CT-22, CT-23.

## 3. Casos que não correram ou falharam

| Caso | Classificação | Incidente | Consequência para os seguintes |
| --- | --- | --- | --- |
| | | | |

## 4. Limitações observadas

Transcrever só o que foi visto. Manter, mesmo sem incidente, o que o
plano já fixou e a sessão confirmou:

- RNF-06 continua parcial, salvo revisão autorizada com evidência nova do calendário de retenção.
- Q-06 continua parcialmente aberta e fora dos 27 requisitos.
- `Tomato_je.jpg` não tem licença confirmada nas evidências. Dizer se a imagem chegou a aparecer e onde a licença, se alguma, foi lida pelo autor.
- Soft 404, se o CT-19 o observou.
- Testes automatizados do I8.3: 280 e 68, total 348, não repetidos.

## 5. Rastreabilidade

Remeter para `matriz-cobertura-testes.md` e para as capturas em
`docs/evidencias/I9/capturas/`. Listar aqui apenas os casos altos sem
captura, se os houver.

## 6. Estado do ambiente no fim

Colar a linha de `contagens` do CT-30, sem segredos. Dizer se `repor`
foi ou não usado. A sessão prevista não o usa.

## 7. O que este relatório não afirma

- Não afirma que produtores ou compradores usaram o protótipo.
- Não afirma melhoria de escoamento, de perdas ou de acesso a mercado.
- Não promove RNF-06.
- Não declara direitos de autor sobre `Tomato_je.jpg`.
- Não substitui a SRS nem os diagramas.

## 8. Trabalho futuro

A avaliação com os produtores entrevistados e com potenciais compradores
fica recomendada como trabalho futuro, fora desta monografia, se o autor
a quiser manter nessa forma.
