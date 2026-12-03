# 7. Segurança, privacidade e integridade

O protótipo implementa os controlos abaixo. Não é um sistema certificado, não foi sujeito a auditoria de segurança externa e não foi avaliada a conformidade com legislação de protecção de dados. Q-06, sobre prazos legais, permanece parcialmente aberta e fora dos 27 requisitos.

| Mecanismo | Implementação | Limite conhecido |
| --- | --- | --- |
| Palavra-passe | Argon2id, `time_cost=3`, `memory_cost=65536`, `parallelism=4`, `hash_len=32`, `salt_len=16` (`passwords.py`). Texto simples só em memória no login ou na criação. Conta inexistente verifica um resumo fictício | Não há recuperação nem rotação. O mínimo é 8 caracteres |
| JWT | HS256, claims `sub`, `iat`, `exp`, `iss`. Segredo obrigatório, sem omissão (`compose.yaml`) | Terminar a sessão não revoga o token. Não há lista de tokens activos |
| Cookie | `kaivita_session`, `httpOnly`, `sameSite=lax`, `path=/`. `Secure` segue o protocolo observado pelo Next.js, não o `x-forwarded-proto` cru | Em HTTP local, `Secure` fica desligado. O Compose de desenvolvimento não usa TLS |
| Autorização | Cada pedido relê `user_actor_access`. O JWT não traz permissões (`authorization.py`) | Corrida residual: uma escrita já iniciada pode coincidir com a revogação noutro pedido. Nas transições de oferta, desde o I8.2, há bloqueio da linha e releitura. O caso geral da representação não ficou eliminado (`docs/evidencias/I8.4/limitacoes-finais.md`) |
| Papel e permissão | Papel comercial em `actor_roles`. Permissão de representação em `user_actor_access` | O papel `producer` é regra da API, não um `CHECK` da base |
| Isolamento | Lista filtrada pela conta. Recurso alheio ou inexistente: 404 opaco | A interface do comprador ainda mostra o formulário Novo actor. A conta não fica globalmente impedida de criar actores. Não acede aos que não representa |
| Validação | Pydantic nos corpos; normalização de email, telefone e URL; CHECK na base | Texto livre não é filtrado quanto a dados pessoais |
| Integridade referencial | Chaves estrangeiras `ON DELETE RESTRICT`. Oferta ligada ao par produto/dono | Não há apagamento em cascata. Também não há comando de apagar na API de negócio |
| Transacções | `CommitBeforeResponse` confirma antes da resposta. Excepção faz rollback (`db.py`) | O desenho responde à leitura imediata pela interface. Não é um teste de falha do disco |
| Concorrência | Índice único da autorização vigente. `CHECK` das transições. Bloqueio na transição da oferta, segundo o I8.2 | A corrida de revogação de acesso permanece como limite |
| Minimização pública | A ficha pública não leva email da conta, resumo, identificador de quem declarou direitos nem valor de contacto sem autorização | Nome, localização, área, descrição e URL podem ser escritos pelo utilizador e ficar públicos. A aplicação avisa e não detecta dados pessoais dentro do texto ou da imagem |
| Divulgação | Finalidade única, aviso com versão, confirmação explícita, no máximo uma autorização vigente | Uma autorização cobre um contacto de cada vez |
| Revogação | Manual, por alteração ou por desactivação. A projecção seguinte omite o contacto | Uma página já aberta no browser só muda na consulta seguinte |
| Auditoria | `offer_status_events` e o histórico de autorizações, sem o valor do contacto | Não há trilha de todas as alterações de perfil ou de preço |
| Logs | O access log conserva método, estado e segmentos conhecidos ou UUID. Query string e segmentos livres saem como `{omitido}` (`access_log.py`). Falha de ligação regista o tipo da excepção, não a URL | Não se afirma que todos os outros logs da stack foram revistos um a um neste dossier |

O isolamento entre a base de desenvolvimento e a base de avaliação é operacional: projecto Compose `kaivita-avaliacao`, volume próprio, portas 5436, 8020 e 3020, emissor JWT distinto. Está em `compose.avaliacao.yaml` e em `docs/evidencias/I8.4/ambiente-avaliacao.md`. Não substitui um controlo de segurança dentro da aplicação.
