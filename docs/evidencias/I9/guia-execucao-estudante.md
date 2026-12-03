# Guia de execução para o estudante — I9

Este guia chega para correr os 30 casos sem assistência. Os procedimentos
estão em `casos-de-teste.md`. Os critérios de fecho estão em
`criterios-aceitacao.md`.

A verificação é do estudante sobre o protótipo. Não é um teste com
produtores ou compradores. Não há participantes para recrutar.

## 1. Antes de abrir o primeiro caso

Confirmar, por esta ordem:

1. Docker Desktop está a correr.
2. http://127.0.0.1:3020/login abre o formulário Entrar.
3. http://127.0.0.1:8020/health mostra `status` ok e `database` up.
4. Na raiz do repositório:

```powershell
powershell -NoProfile -File scripts\avaliacao.ps1 contagens
```

A preparação do I9, em 27 de Novembro de 2026, encontrou:

```text
projecto=kaivita-avaliacao volume=kaivita-avaliacao-pgdata base=kaivita_avaliacao portas=5436,8020,3020
contagens users=3 actors=2 products=2 offers=2 contacts=2 authorizations=1 events=1 alembic=0008_offer_status_events
```

Se a interface estiver em baixo e esta linha, depois de `subir`, voltar
a aparecer, o volume está no ponto de partida.

```powershell
powershell -NoProfile -File scripts\avaliacao.ps1 subir
```

`subir` não apaga dados. Pode usar-se.

Parar e falar com o autor, sem executar mais nada, se:

- as contagens forem outras, porque já houve uma sessão ou um `verificar`;
- a base não for `kaivita_avaliacao`;
- o Alembic não for `0008_offer_status_events`;
- o health não ficar `up`.

Não executar `repor`, `recuperar -Sobrepor` nem `docker compose down -v`.
Não lançar pytest nem Playwright contra este ambiente.

## 2. Palavras-passe

Abrir o ficheiro `.env.avaliacao` no editor, nesta máquina. Usar:

| Conta | Email | Variável |
| --- | --- | --- |
| Produtor | `produtor@avaliacao.example` | `AVALIACAO_PASSWORD_PRODUTOR` |
| Comprador | `comprador@avaliacao.example` | `AVALIACAO_PASSWORD_COMPRADOR` |
| Consulta | `consulta@avaliacao.example` | `AVALIACAO_PASSWORD_CONSULTA` |

Escrever o valor só no formulário de login. Não o copiar para o CSV,
para as observações, para uma captura, para o Git nem para a monografia.
Se uma captura mostrar o formulário, o campo da palavra-passe deve estar
vazio ou mascarado.

## 3. Duas janelas

- **Janela normal.** Do CT-03 ao CT-28, com o produtor. Não terminar essa sessão no meio.
- **Janela privada.** CT-07 com o comprador, terminar sessão. CT-08 com a consulta, terminar sessão. Do CT-16 em diante, a mesma janela privada sem login, como visitante. Quando um caso pedir «Ver contactos» outra vez, carregar de novo. A página antiga pode mostrar o resultado anterior.

A janela privada não partilha o cookie da janela normal.

Não criar actores com o comprador nem com a consulta. Não carregar em Criar actor nessas contas.

## 4. O que não se mexe

Deixar quietos, na cooperativa:

- Tomate de demonstração e a oferta de 120.00 MZN;
- Feijão de demonstração e o rascunho;
- o telefone `+99955501001`;
- o email `contacto.sintetico@avaliacao.example`.

Não arquivar esses produtos. Não retirar a oferta do tomate. Não revogar esse email. Os casos que retiram ou arquivam usam a Couve e o Milho.

A fotografia do tomate, se aparecer, é `Tomato_je.jpg`. A licença não está confirmada. Não a legendar como direito verificado.

## 5. Fotografia para o CT-11

Antes da sessão, se for possível, escolher um endereço `https://` de uma fotografia própria ou de um ficheiro cuja licença tenha sido lida na página de origem. Anotar, fora do Git se incluir dados pessoais, onde essa licença foi lida.

Servem para o passo de recusa, e não como fotografia aceite:

- `http://example.com/cebola-verificacao.jpg`
- qualquer endereço com `localhost`, `127.0.0.1` ou IP privado

Se não houver endereço com licença confirmada, o CT-11 fica Bloqueado depois da recusa do `http://` e a sessão segue. Não substituir por `Tomato_je.jpg`.

## 6. Folha de percurso

Preencher à medida que os endereços aparecem. Os casos seguintes pedem estes nomes.

| Peça | Nome | Endereço copiado da barra |
| --- | --- | --- |
| Actor de trabalho | Banca Sintética do Estudante | |
| Produto principal | Cebola de verificação | |
| Oferta principal | Cebola de verificação | |
| Contacto revogado | WhatsApp `+99955501901` | |
| Contacto alterado | `contacto.alterado@avaliacao.example` | |
| Produto retirado | Couve de retirada | |
| Produto arquivado | Milho de arquivo | |

## 7. Como registar

Para cada caso, no `registo-resultados.csv`:

- `resultado_observado`: uma frase com o que a página mostrou;
- `classificacao`: Aprovado, Reprovado ou Bloqueado;
- `observacoes`: limite conhecido, desvio ou a razão do bloqueio;
- `evidencias`: os nomes `CT-XX-01.png`, separados por espaço.

Classificações:

- **Aprovado.** O resultado esperado aconteceu. Uma limitação já escrita no caso, como o soft 404 ou a imagem do tomate sem licença, não impede o aprovado se o texto previsto aparecer e a observação a mencionar.
- **Reprovado.** A página fez outra coisa. Abrir uma linha em `registo-incidentes.md`.
- **Bloqueado.** Faltou uma condição, o ambiente caiu, ou o CT-11 não tem endereço HTTPS. Dizer qual. Os casos que dependem dele, se ainda puderem correr, correm. Se não puderem, ficam Bloqueado com a dependência indicada.

Não deixar um caso em Não executado se foi tentado. Não preencher um caso que não foi tentado com um resultado imaginado.

O CSV é UTF-8 com BOM e usa ponto e vírgula. Abrir no Excel por duplo clique. Se os acentos falharem, usar Dados > De Texto/CSV, UTF-8 e separador ponto e vírgula. Não mudar o separador do ficheiro.

As capturas vão para `docs/evidencias/I9/capturas/`. Criar a pasta na primeira captura. Nome: `CT-01-01.png`, `CT-01-02.png`, `CT-02-01.png`. Duas chegam na maior parte dos casos. Três só no CT-27. Não fotografar cada clique.

Não capturar `.env.avaliacao`, tokens, cookies, a documentação da API com sessão, nem dados pessoais reais. Os emails `@avaliacao.example` e os telefones `+999` são sintéticos e podem sair na captura.

## 8. Sequência e tempos

Correr pela ordem CT-01 a CT-30. Estimativa: 4 horas e 30 minutos a 5 horas.

| Bloco | Casos | Tempo | Janela |
| --- | --- | ---: | --- |
| Sessão e actores | CT-01 a CT-08 | 50 min | normal; privada no CT-07 e CT-08 |
| Produtos e oferta publicada | CT-09 a CT-15 | 60 min | normal, produtor; privada só para ler o CT-15 |
| Descoberta | CT-16 a CT-19 | 35 min | privada, sem login |
| Contactos | CT-20 a CT-23 | 45 min | normal e privada |
| Ciclo, arquivo e saída | CT-24 a CT-28 | 50 min | normal e privada |
| Teclado, largura e reinício | CT-29 e CT-30 | 35 min | sem sessão; produtor só para reler |

Pausa possível depois do CT-19. Deixar os contentores no ar. Não executar `repor`.

Dependências que não se podem inverter:

- CT-04 antes de produtos, ofertas e contactos da Banca.
- CT-06 tem de terminar com o papel Produtor marcado.
- CT-12 e CT-13 antes do CT-14. O CT-13 deixa o rascunho incompleto.
- CT-14 antes da descoberta, dos contactos públicos e da suspensão.
- CT-24 termina com a Cebola outra vez publicada. Não a retirar.
- CT-25 usa a Couve. CT-26 e CT-27 usam o Milho. Não reutilizar a Cebola para a retirada nem para o arquivo.
- CT-28 só depois do CT-27.
- CT-30 só no fim, com `parar` e `subir`.

## 9. Onde olhar

| Necessidade | Onde |
| --- | --- |
| Quase todos os casos | Interface http://127.0.0.1:3020 |
| Visitante | Janela privada, sem login, em `/ofertas` |
| Comprador | Janela privada, CT-07 |
| Consulta | Janela privada, CT-08 |
| Largura móvel | CT-29, emulação ou janela a 360 px; também 1280 px |
| Saúde da API | CT-30, http://127.0.0.1:8020/health |
| Contagens e Alembic | `scripts\avaliacao.ps1 contagens`, no início e no CT-30 |
| Reinício | `parar` e depois `subir`, só no CT-30 |

Não é preciso SQL. Não é preciso abrir `/docs` nem a consola da base. A evidência dos eventos de oferta sem ecrã, das chaves estrangeiras e do hash das palavras-passe continua nos testes do I8.3, listados na matriz.

## 10. Se alguma coisa falhar

- Mensagem «Credenciais inválidas.» com a palavra-passe que acabou de ser lida: confirmar o email e a variável. Não inventar outra conta.
- A página fica em «Serviço indisponível»: ver `/health`. Se a API estiver em baixo, `subir` outra vez. Não usar `repor`.
- Um caso alta reprova: registar o incidente, continuar os casos que não dependam desse resultado, e não corrigir código durante a sessão.
- O CT-11 sem fotografia própria: Bloqueado na parte da declaração. A Cebola publica-se na mesma, sem imagem.
- No fim, preencher o modelo de relatório com o CSV. Não tratar células vazias como aprovadas.

## 11. Comandos que não entram na sessão

`repor -Confirmar`, `verificar`, `backup`, `recuperar`, pytest, Playwright e qualquer comando sem `-p kaivita-avaliacao`. O guia operacional do I8.4 explica o que cada um faz. Nesta sessão só entram `contagens`, e no CT-30 também `parar` e `subir`.
