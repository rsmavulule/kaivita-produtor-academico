# 12. Matriz de fontes técnicas

As referências são internas. Servem para o responsável confirmar a frase no repositório. Não entram na bibliografia científica como fontes externas.

| Afirmação | Fonte primária | Fonte de verificação | Leitura |
| --- | --- | --- | --- |
| Tag funcional `v1.0.0` no commit `724338a` | Git | `git rev-parse v1.0.0` | Comprovada |
| Commit `8d7deef` só documental | `git diff --stat v1.0.0 HEAD` | os dois ficheiros do I9 | Comprovada |
| Três processos e BFF no Next.js | `compose.yaml`, `frontend/lib/session.ts` | `docs/evidencias` não substituem o código | Comprovada no código |
| Cabeça Alembic `0008_offer_status_events` | `backend/alembic/versions/0008_offer_status_events.py` | CT-30-01.png, reportada | Código comprovado; captura reportada |
| Argon2id e parâmetros | `backend/app/passwords.py` | `backend/tests/test_auth.py` no conjunto I8.3 | Código comprovado; execução reportada |
| JWT sem permissões | `backend/app/tokens.py` | o mesmo | Comprovada no código |
| 404 opaco | `backend/app/actors.py`, `authorization.py` | CT-07, captura local | Código comprovado; figura não publicável |
| `coverage_area` | `identity.py`, migração `0007` | CT-06-01.png | Comprovada |
| Declaração de direitos | `products.py`, `ck_products_image_rights` | CT-11; licença do ficheiro não confirmada | Mecanismo comprovado; licença não confirmada |
| Transições de oferta | `offers.py`, `ck_offer_status_events_transition` | `test_offers.py`, reportado | Código comprovado |
| Histórico de autorizações sem o valor | `publication.py` | CT-22-01.png, CT-23-01.png | Comprovada |
| Commit antes da resposta | `backend/app/db.py` | relatório do I5.5 no histórico `4d049b1` | Código comprovado |
| Log sem query string | `backend/app/access_log.py` | `docs/evidencias/I8.2/logs-verificacao.txt` | Código comprovado; log reportado |
| 280 e 68, duas vezes | `docs/evidencias/I8.3/relatorio-final.md` | ficheiros de resultado na mesma pasta | Reportada. Não reexecutada |
| 26/27 e RNF-06 parcial | `docs/evidencias/I8.4/matriz-rastreabilidade-final.md` | parecer I9, que não os altera | Reportada e conservada |
| Oito casos de uso | `docs/evidencias/I8.4/matriz-casos-de-uso-final.md` | diagrama `01B` | Reportada; nomes conferidos no diagrama |
| 30/30 manuais | `docs/evidencias/I9/relatorio-final.md` e CSV | parecer | Reportada pelo estudante |
| 31 e 20 capturas | `inventario-capturas.md` e `git ls-files` | inspecção I9.3 | Comprovada na reconciliação posterior |
| Diagramas desactualizados em pontos altos | `docs/srs/diagramas/` | capítulo 8 deste dossier | Comprovada nos rótulos lidos; actividades em leitura geral |
| README atrás do código | `README.md` | comparação com `main.py` e a migração `0008` | Comprovada |
| Ausência de efeito sobre vendas ou perdas | não há instrumento disso no I8 nem no I9 | parecer e síntese do I9 | Não confirmado, e não deve ser afirmado |
| Q-06 | `docs/evidencias/I8.2/retencao-q06.md` | limitações I8.4 | Proposta reportada, não decisão |

Quando o capítulo da monografia citar um número, o caminho desta tabela deve ser o que o autor confere. Se o caminho e o código divergirem, prevalece o código da tag `v1.0.0`.
