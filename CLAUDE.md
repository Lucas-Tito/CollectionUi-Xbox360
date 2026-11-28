# CollectionUI: coleções para o Xbox 360

App nativo (`.xex`) para consoles RGH/JTAG com FreeStyle Dash 3: lê a biblioteca do `content.db` da FreeStyle
(só leitura) e organiza os jogos em coleções guardadas num `colecoes.txt` ao lado do `.xex`. O código está em `app/`
(`main.cpp` e `app/src/`), a prévia de PC em `previa/`, as ferramentas de console em `ferramentas/` e a toolchain
em `toolchain/`. Decisões numeradas em `docs/design-decisions.md` (o código cita os números), formatos, fontes de
dados e ferramentas em `docs/technical-notes.md`.

## Regras do projeto

- Conversa em português. O que o visitante lê é em inglês desde o commit 35d5ffb: interface, README, `docs/`,
  notas de release e mensagens de commit. Comentários de código seguem em português.
- Commits atômicos, mensagem com o porquê, **sem nenhuma atribuição ao Claude** (nada de `Co-Authored-By` nem
  `Claude-Session`). Identidade local do repo: conta pessoal Lucas-Tito. Commitar sem pedir; **push e release só
  quando o mantenedor pedir**. Trabalho direto na `master`.
- Repositório **público**: nada pessoal (IPs, caminhos de casa, nomes de máquinas, e-mail) entra em commit nem em
  release. Isso fica em `~/.config/collectionui/console.env` e `~/.config/bt3xbx/maquinas.env`, fora do repo.
- `gh` que escreve (push, release, issue) só pela conta pessoal, sem trocar a conta ativa:
  `GH_TOKEN=$(gh auth token --user Lucas-Tito) gh ...`. A conta de trabalho volta `HTTP 404` em `/releases`, que
  parece repo inexistente e é falta de permissão. Issue criada pela conta errada não se transfere.
- **Nenhum dado proprietário no repo nem no release**: o XDK fica em `sdk/` (ignorado), capas, fotos do console,
  `fichas.txt`, `vault.txt` e cópias do `colecoes.txt` ficam em `local/` e `backups/` (ignorados). Nunca `git add -f`
  nesses lugares.
- O que não se versiona (fotos, propostas, testes de console, backups de `.xex`) mora em `local/`. Worktree, se
  precisar, em `.worktrees/<frente>`.
- Antes de apagar qualquer coisa (no PC ou no console), listar e reconhecer o conteúdo; caminho e tamanho não bastam.
  Coisa em caminho errado: oferecer mover antes de apagar.
- Desenho existente não é restrição: antes de dizer que algo não cabe, separar o que é físico (1280 px, glifo que o
  atlas não tem, XDK sem C++11) do que é só o jeito de hoje, e propor mudar com o custo medido.
- Toda mudança de tela vai junto na prévia (`previa/template.html` e `previa/metro.js` espelham o `Desenhar()`
  chamada por chamada). Proposta de tela se mostra antes em página (`local/propostas/`), e o mantenedor aprova.

## Agentes

Todo agente lançado escolhe o modelo. Tarefa manual ou mecânica (varrer log, ler arquivos, montar pacote,
implementar com especificação fechada) vai para `model: "sonnet"`; quem lança fica com a avaliação do que voltar.
O modelo maior só para julgamento fino (desenho, revisão adversarial), dizendo por quê.

## Passagem de chat

Um chat longo perde o começo quando o contexto é resumido, e um chat novo só sabe o que está escrito. Quando o
contexto estiver grande, quando o mantenedor pedir ou antes de parar por muito tempo:

1. **Decisões** do mantenedor vão para `docs/design-decisions.md` (número novo, ou ajuste no que mudou, com o que foi
   rejeitado). **Aprendizados** que custaram rodada vão para a seção "Lições" deste arquivo. Os dois num commit.
2. **Estado** vai para a memória `passagem` (um arquivo só, sobrescrito a cada passagem, com a data no topo): o que
   está commitado e não subiu, a última release, o que está no console (build, md5, backup do anterior, o que sobrou
   de teste), o que foi pedido e não terminou, e as perguntas em aberto com o mantenedor. O que vale para sempre vai
   para a memória própria do assunto, não para a passagem.
3. **Conferir antes de escrever**: `git status -sb` depois de `git fetch`, `git log origin/master..`, a lista de
   releases e de issues abertas, e o md5 do Release em `app/build/Release/bin/`. Escrever o que eles mostram, não o
   que se lembra. O console não se consulta para isso: o estado dele é o da última subida registrada.
4. Dizer ao mantenedor, numa lista curta, o que foi escrito e onde, e o que ficou de fora.

Chat novo: ler a memória `passagem` e rodar as conferências do item 3 antes de agir.

## Console

Xbox 360 RGH com FreeStyle e Dash Launch (o plugin **xbdm** abre o app). Rede por cabo, IP por DHCP: muda, e o
mantenedor diz o do dia. **Nunca varrer a rede** nem sondar a porta 730 com conexão crua (`/dev/tcp`, `nc`): rodar a
ferramenta direto com o IP. As duas coisas vieram antes de fatal crashes.

- Trava de uso compartilhada com o bt3xbx (`~/.config/console360/uso.lock`); as ferramentas a pegam sozinhas.
- Só se abre o app com o console parado na dashboard, e toda abertura tem vigia com limite. Sessão do mantenedor
  não se toca: sem ele dizer que o console está livre, nada de FTP nem xbdm.
- Pode subir build por FTP sem pedir; se demorar, parar e perguntar em vez de insistir.
- **Rodada de fotos**: `ferramentas/fotos-console.py` com um roteiro de `ferramentas/roteiros/`. Sobe, abre, fotografa,
  volta à dashboard e confere que o `colecoes.txt` não mudou.
- **Rodada livre**: só subir a build (`local/teste-indie/teste-indie.py preparar <ip>`, que guarda o `.xex` anterior)
  e avisar. Nunca roteiro, nunca abrir o app: o teste é do mantenedor, e nele o START grava de verdade. Depois,
  `teste-indie.py log <ip>` puxa o log, quando ele pedir.

## Build e release

- `toolchain/build.sh app CONFIG=Release` para o console (sem `CONFIG` sai só o Debug). Conferir que o md5 que a
  ferramenta sobe é o do Release que acabou de compilar.
- Prévia: `previa/montar.py` gera `previa/build/previa.html`.
- Release: zip com a pasta `CollectionUI/` (o `.xex` Release e `app/media/`), nome `CollectionUI-vX.Y.Z.zip`; notas em
  inglês no formato das anteriores (o que mudou, por tela, e "Installing" no fim). O `--target` do
  `gh release create` exige o SHA inteiro (`git rev-parse HEAD`); o abreviado volta `HTTP 422`.

## Lições que custaram rodadas

- O FTP da FreeStyle atende uma conexão por vez e só com o console parado nela. Envio: nome temporário, `DELE`,
  `RNFR`/`RNTO`, md5. O canal de dados do `STOR` às vezes estoura o tempo no meio: como o envio usa nome temporário, o
  `.xex` antigo fica intacto; repetir **uma vez** só o `.xex` e conferir que não sobrou temporário. De novo, parar.
- Uma rodada subiu o Release velho porque só o Debug tinha sido compilado (19/11).
- A fonte da ATG lê x negativo como "a partir da borda direita": texto saindo pela esquerda era desenhado 1280 px
  adiante. Recuar a janela da fonte e passar x positivo.
- O atlas é Latin-1: aspas curvas, travessões, reticências, ™ e ® precisam ser trocados pelo que ele tem antes de
  desenhar, senão saem `?` ou quadrado.
- Animação por exponencial nunca chega e salta quando é cortada: usar uma curva que para com velocidade zero.
- O Playwright local não abre `file://`: servir a página por HTTP local para olhar ou fotografar.
- TitleId não é único (disco 2 e instalação repetida usam o do disco 1); o ContentItemId é. Coleção grava TitleId,
  e jogo com TitleId zero não pode entrar (a releitura o descartaria em silêncio).
