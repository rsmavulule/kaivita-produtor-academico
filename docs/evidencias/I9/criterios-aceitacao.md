# Critérios de aceitação — I9

Aceitação funcional pelo estudante, no ambiente local de avaliação, sobre
o candidato `v1.0.0-rc.1`. Não é avaliação de usabilidade. Não é
validação empírica com os produtores entrevistados nem com potenciais
compradores. Não exige 100% de revalidação normativa: 26 requisitos já
estão validados por testes automatizados e RNF-06 permanece parcial.

Os critérios aplicam-se depois da execução. Nesta preparação todos os
casos estão Não executado, por isso o protótipo ainda não fica aceite
pelo I9.

## Condições

1. Todos os casos aplicáveis foram executados. Aplicável é o caso cuja pré-condição existia. CT-11, na parte da declaração, deixa de ser exigível se o autor não tiver um endereço HTTPS com licença por ele confirmada. Essa parte fica Bloqueado, com a razão escrita, e não conta como omissão.
2. Os casos de prioridade alta terminam Aprovado, ou ficam com incidente que o autor classifica como limitação já conhecida e não bloqueadora. Um Reprovado num caso alto impede a aceitação até haver decisão escrita do autor.
3. Não há defeito bloqueador em aberto. Bloqueador é o que impede o percurso de entrar, publicar uma oferta completa, encontrá-la sem sessão, ocultar um contacto revogado ou terminar a sessão.
4. Falhas e limitações ficam no CSV e em `registo-incidentes.md`, com o que foi visto. Não se completa um resultado em falta.
5. Cada caso alto aponta para os requisitos da matriz e para as capturas nomeadas. Um caso aprovado sem evidência mínima pedida fica por fechar.
6. Os resultados do I8.3 permanecem citados e não são substituídos por esta sessão. Não se volta a correr a suite contra `kaivita_avaliacao`.
7. RNF-06 conserva a classificação parcial, salvo evidência nova que cubra o calendário de retenção da secção 10 da SRS e revisão expressamente autorizada. Os casos CT-20 a CT-23 não bastam para o promover.
8. Q-06 conserva-se parcialmente aberta e fora dos 27 requisitos.
9. O relatório final diz que a verificação foi feita pelo estudante. Não descreve participantes, consentimentos de investigação nem ganhos de escoamento.

## Casos altos

CT-01, CT-02, CT-03, CT-04, CT-07, CT-08, CT-09, CT-12, CT-13, CT-14,
CT-16, CT-18, CT-19, CT-20, CT-21, CT-22, CT-23, CT-24, CT-25, CT-26,
CT-27, CT-28.

## Casos médios

CT-05, CT-06, CT-10, CT-11, CT-15, CT-17, CT-29, CT-30.

Um Reprovado médio regista-se e discute-se na monografia como limite ou
defeito não bloqueador, salvo se na prática impedir um caso alto. CT-29
não reclassifica RNF-01 nem RNF-02. CT-30 não substitui os testes de
integridade referencial.

## Limitações que não reprovam, se forem as já descritas

- «Actor não encontrado.» em vez de uma página intitulada acesso negado.
- Soft 404: texto «Oferta não encontrada.» com HTTP 200 na página Next.js.
- `Tomato_je.jpg` sem licença confirmada, ou imagem omitida quando o anfitrião não responde.
- Terminar a sessão sem revogar o JWT.
- Botão Republicar ainda visível com produto arquivado, desde que o estado não volte a Publicada e surja «O produto está arquivado.»
- Ausência de registo público, recuperação de palavra-passe, backoffice, frete, encomendas e pagamentos.

Qualquer uma destas, se vier acompanhada de perda de dados, de contacto privado à mostra ou de escrita pela conta de consulta, deixa de ser limitação conhecida e passa a incidente.

## Decisão

O modelo de relatório tem três fechos possíveis, a escolher depois da
execução:

- **Aceite para demonstração académica**, se as condições acima se cumprirem.
- **Aceite com reservas**, se os casos altos passarem e houver reprovados médios ou bloqueios justificados, todos escritos.
- **Não aceite**, se um caso alto falhar num ponto bloqueador ou se houver casos altos por executar sem razão registada.

A decisão é do autor, depois de ele próprio ter executado os casos.
