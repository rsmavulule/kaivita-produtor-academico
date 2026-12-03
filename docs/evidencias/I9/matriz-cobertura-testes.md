# Matriz de cobertura dos testes — I9

Os 30 casos manuais foram executados pelo estudante e ficaram registados
como aprovados. Esta matriz diz o que cada um evidencia e o que continua
a depender das suites do I8.3. A execução manual não promove RNF-06 nem
fecha Q-06.

Fonte normativa: SRS v1.1. Classificação técnica herdada do I8.4:
26 requisitos validados, RNF-06 parcial, Q-06 parcialmente aberta e fora
do denominador. O I9 não altera essa classificação enquanto os casos
não forem executados e, no caso do RNF-06, enquanto não houver evidência
nova suficiente e revisão autorizada.

Evidência automatizada conservada, não repetida aqui:

- `docs/evidencias/I8.3/pytest-resultados.txt` — 280 testes, duas execuções;
- `docs/evidencias/I8.3/playwright-resultados.txt` — 68 testes, duas execuções consecutivas;
- `docs/evidencias/I8.3/validacao-rnf02.md`;
- `docs/evidencias/I8.3/rastreabilidade.md`.

Total herdado: 348. Essas suites não se correm contra `kaivita_avaliacao`.

## Requisitos

| ID | Casos manuais | Evidência anterior, conservada | Nota depois da execução |
| --- | --- | --- | --- |
| RF-01 | CT-04, CT-05 | Automatizada, I8.3. O manual confirma o percurso na Banca. | CT-05 é a actualização da área, distinta da localização. |
| RF-02 | CT-09, CT-10, CT-11, CT-26 | Automatizada. | CT-11 pode ficar Bloqueado sem endereço HTTPS do autor. Isso não reabre o requisito técnico. |
| RF-03 | CT-12, CT-13, CT-14, CT-15, CT-24, CT-25, CT-27 | Automatizada. | O manual percorre rascunho, publicação, suspensão, republicação, retirada e a recusa com produto arquivado. |
| RF-04 | CT-17, CT-18 | Automatizada. | Não há filtro por área de actuação. O requisito pede localização geral. |
| RF-05 | CT-18, CT-21 | Automatizada. | O tomate mostra só o email sintético autorizado. A Cebola mostra o contacto só depois do CT-21. |
| RF-06 | CT-15, CT-18 | Automatizada. | Texto informativo, sem frete. |
| RF-07 | CT-16, CT-19, CT-24, CT-25, CT-27 | Automatizada. | O visitante não inicia sessão. |
| RF-08 | CT-01, CT-02, CT-03, CT-07, CT-08, CT-28 | Automatizada. | A recusa a outro utilizador aparece como «Actor não encontrado.» |
| RF-09 | CT-06 | Automatizada. | Substituir papéis troca o conjunto inteiro. O actor continua a ser um só. |
| RF-10 | CT-20, CT-21, CT-22, CT-23 | Automatizada. | O histórico na ficha do contacto é o rasto visível da autorização. |
| RB-01 | CT-06, CT-08 | Automatizada. | O papel Produtor da cooperativa não dá escrita à conta de leitura. |
| RB-02 | CT-09, CT-27 | Automatizada, na fronteira da API. | O manual não prova o `INSERT` directo na base. Esse limite fica no teste de backend. |
| RB-03 | CT-07 | Automatizada. | O comprador não abre a Banca nem a cooperativa. |
| RB-04 | CT-13, CT-15 | Automatizada. | Inclui preço inválido, publicação incompleta e oferta publicada que tem de continuar válida. |
| RB-05 | CT-12, CT-13 | Automatizada. | Rascunho vazio permitido. Quantidade zero com Disponível recusada. |
| RB-06 | CT-15, CT-16, CT-19, CT-24, CT-25, CT-27 | Automatizada. | O CT-15 vê a oferta publicada como Indisponível e volta a deixá-la Disponível. Rascunho, endereço inexistente, suspensa, retirada e produto arquivado estão nos outros casos. |
| RB-07 | CT-18, CT-20, CT-21, CT-22, CT-23 | Automatizada. | O telefone inicial da cooperativa não sai na ficha do tomate. |
| RB-08 | CT-11, CT-18 | Automatizada. | A declaração é a afirmação do representante. `Tomato_je.jpg` não fica com licença afirmada. |
| RB-09 | CT-15, CT-18 | Automatizada. | Não há entidade de transporte no ecrã. |
| RB-10 | CT-07, CT-08 | Automatizada para pedidos sequenciais. | A corrida entre revogação e um pedido já aberto não se ensaiou. Continua risco residual, não bloqueador. |
| RNF-01 | CT-29 | Automatizada, viewports 360 e 1280 nos E2E. | O CT-29 é a observação do estudante. Não substitui a suite nem é estudo de usabilidade. |
| RNF-02 | CT-02, CT-13, CT-29 | Automatizada, incluindo teclado nos E2E e `validacao-rnf02.md`. | O manual vê mensagens concretas e o Tab da pesquisa e do login. |
| RNF-03 | CT-01, CT-02, CT-03, CT-28 | Automatizada. | O estudante não inspecciona Argon2id, cookie `HttpOnly` nem expiração do JWT. Terminar a sessão apaga o cookie. |
| RNF-04 | CT-07, CT-13, CT-30 | Automatizada para chaves e validação no servidor. | O CT-30 mostra que o volume sobrevive a `parar` e `subir`. Não substitui os testes de integridade referencial. |
| RNF-05 | Nenhum caso manual | As duas suites do I8.3 e os ficheiros de resultado. | Não repetir as suites no I9. Não as apontar à base de avaliação. |
| RNF-06 | CT-20, CT-21, CT-22, CT-23 ilustram a ocultação | Parcial no I8.4. Continua parcial. | Falta o calendário de retenção da secção 10. Texto livre e fotografia não são inspeccionados pela aplicação. Os casos manuais não promovem o requisito. |
| RNF-07 | CT-21, CT-22, CT-23 mostram o histórico de autorizações | Automatizada para o histórico e para `offer_status_events`. | Não há ecrã dos eventos de oferta. Não se pede SQL para os ver. A evidência desses eventos fica em `backend/tests/test_i82_offer_events.py` e no resultado do I8.3. |

## Casos de uso

| UC | Casos | Critério da SRS que o estudante pode ver |
| --- | --- | --- |
| UC-01 | CT-01, CT-02, CT-03, CT-28 | Sessão com credenciais válidas, recusa das inválidas, fim de sessão. |
| UC-02 | CT-04, CT-05, CT-07, CT-08 | O representante edita a Banca. Comprador e consulta não a editam. |
| UC-03 | CT-06 | Produtor e Comprador no mesmo actor, sem segunda ficha. |
| UC-04 | CT-09, CT-10, CT-26, CT-07 | O produto fica na Banca. O comprador não o abre. |
| UC-05 | CT-12, CT-13, CT-14, CT-24, CT-25 | Rascunho permitido. Publicação incompleta recusada. Suspensão, republicação e retirada. |
| UC-06 | CT-16, CT-17, CT-18, CT-19 | Visitante vê o publicado e não vê o rascunho. |
| UC-07 | CT-20, CT-21, CT-22, CT-23 | Sem autorização fica oculto. Depois da revogação ou da alteração, a consulta seguinte também. |
| UC-08 | CT-15, CT-18 | Condições em texto, sem serviço logístico. |

O administrador desenhado no diagrama 01B não tem caso. Não há backoffice. A criação de contas continua fora da interface, em `python -m app.create_user`. Não é um caso em falta nos 27 requisitos.

## O que o manual não cobre, de propósito

- Hash da palavra-passe, conteúdo do cookie e revogação do JWT.
- Chaves estrangeiras, `ON DELETE RESTRICT` e `CHECK` vistos por SQL.
- Papel de produtor contornado por escrita directa na base.
- Tabela `offer_status_events`.
- Desempenho medido no I8.3.
- Calendário de retenção e enquadramento legal de Q-06.
- Conformidade WCAG, carga, produção pública e avaliação com utilizadores finais.

Esses pontos ou já têm evidência automatizada, ou estão fora do protótipo, ou permanecem limites escritos no I8.4.
