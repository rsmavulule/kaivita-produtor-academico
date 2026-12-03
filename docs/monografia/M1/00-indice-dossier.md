# Dossier técnico consolidado — M1.1

Kaivita Produtor Académico. Versão funcional congelada: tag `v1.0.0`, commit `724338a82457cf04b939527127c250d279fd43e6`. Parecer do I9: aprovado com limitações.

Este dossier reúne, para a redacção da monografia de Licenciatura em Desenvolvimento de Software da USTM — FCTI, a descrição do protótipo efectivamente implementado. Não é um incremento de desenvolvimento e não substitui a SRS v1.1.

## Delimitação das fontes

A descrição funcional corresponde ao código da tag `v1.0.0`. O commit posterior `8d7deef75fd0da82f0bb5cc33767366be749102b` altera apenas `docs/evidencias/I9/inventario-capturas.md` e espaços finais em `docs/evidencias/I9/casos-de-teste.md`. Não muda comportamento, testes, esquema nem resultados.

O `README.md` da mesma tag descreve um estado anterior, com Alembic `0006` e sem a interface pública dos contactos. A fonte do comportamento é o código e as evidências I8 e I9, não esse README.

As referências internas são caminhos do repositório, identificadores de requisitos e commits. Não são referências bibliográficas externas.

## Leitura

| Ficheiro | Conteúdo |
| --- | --- |
| `01-identificacao-e-escopo.md` | Finalidade, actores, incluído, excluído e versão |
| `02-processo-desenvolvimento.md` | Incrementos I0 a I9 e carácter do processo |
| `03-arquitectura.md` | Camadas, percurso do pedido e módulos |
| `04-tecnologias.md` | Versões declaradas e onde são usadas |
| `05-modelo-dados.md` | Entidades, restrições e migrações |
| `06-implementacao-funcional.md` | Dez mecanismos, com excertos curtos |
| `07-seguranca-privacidade-integridade.md` | Controlos implementados e limites |
| `08-reconciliacao-uml.md` | Diagramas face à implementação |
| `09-verificacao-e-testes.md` | Automatizada, manual e rastreabilidade |
| `10-resultados-e-limitacoes.md` | O que foi demonstrado e o que não foi |
| `11-evidencias-monografia.md` | Capturas elegíveis e lacunas |
| `12-matriz-fontes-tecnicas.md` | Onde confirmar cada afirmação |
| `DOSSIER-TECNICO-CONSOLIDADO-v1.0.md` | O mesmo conteúdo, num só documento |

## Como ler uma afirmação

- Comprovada: está no código da tag ou numa evidência de execução citada.
- Reportada: consta de um relatório de incremento e não foi reexecutada neste dossier.
- Inferência técnica: leitura do código, identificada como tal.
- Não confirmada: falta evidência. O texto diz o que falta, em vez de completar a lacuna.
