# 11 — Solução de Problemas

Armadilhas reais e lições aprendidas (do desenvolvimento do Keyboard Only e dos outros mods).

## O mod não carrega

- **Não está empacotado certo?** O arquivo em `<game>/mods/` precisa terminar em **`.mod.zip`** e conter `main.js` + `manifest.json` + `assets/` na **raiz** do zip.
- **Zip com `\` nos caminhos:** `Compress-Archive` do PowerShell grava barras invertidas → o Selene rejeita. Use `7z`, `zip` (Unix) ou `jszip`/`archiver` no Node.
- **`id` ausente/duplicado:** garanta um `project-selene.id` único (`npx project-selene-set-id`).
- **`"type": "module"` faltando** no `package.json` → o `main.js` não importa como ESM.

## O jogo congela / tela preta após ativar o mod

- **Esqueceu o `return super.update()`** no `Injectable(Game)`. Sem chamar o super, o jogo para. Sempre repasse para o original.
- **Exceção não tratada no loop.** Um `throw` no `update()` todo frame trava tudo. Envolva sua lógica em `try/catch` e logue o erro.

## "Unexpected end of JSON input" ao iniciar

- Um **`.json-patch` inválido** ou um `path` errado faz o jogo falhar ao parsear o JSON-alvo. Valide o JSON do patch e confira a hierarquia do `path` contra o arquivo original em `terra/data/...`.
- Confirme que o arquivo está em `assets/` no **caminho espelhado** e com sufixo **`.json-patch`**.

## Acesso a `g_player`/globais retorna `null`

- Esses singletons só existem **depois do boot**. Não acesse no `main()` direto. Acesse dentro do `update()` (que só roda com o jogo vivo) e/ou guarde a instalação de hooks atrás de um `ensureX()` idempotente que **tenta de novo** até o alvo existir:

```ts
export function ensureHook(): boolean {
    if (installed) return true;
    const obj: any = /* singleton */;
    if (typeof obj?.metodo !== 'function') return false;  // ainda não → tenta no próximo frame
    /* instala */
    installed = true;
    return true;
}
```

## `vec.set(...)` não faz nada (falha silenciosa)

`Vec2.set(outro)` espera `outro.v` (array interno do gl-matrix). Passar `{x, y}` **não dá erro e não faz nada**. Use **`vec.setC(x, y)`** com números crus, ou `vec.setZero()`.

## A ação de input não dispara / dispara errado

- O jogo limpa `started`/`ended` das ações no fim do tick dele. Se o tick do seu mod roda depois, `hasStarted()` pode já ter sido limpo. **Solução:** escute `keydown`/`keyup` no `window` e case `e.code` contra os binds — confiável e respeita rebind.
- Ignore eventos quando o foco está num campo de texto (`INPUT`/`TEXTAREA`/`contentEditable`).

## Hot reload acumula listeners/sockets/hooks

- Tudo que você instala (listeners de `window`, sockets Node, monkey-patches, `mod.inject`) precisa ser desfeito no **`export function unload()`**. O Selene chama `unload()` antes de recarregar; se você não limpar, cada reload empilha mais um listener/hook.

## Monkey-patch aplicado duas vezes

Ao patchar um **protótipo**, marque-o (`proto.__meuWrap = true`) e cheque antes de embrulhar. Sem isso, vários `ensure` ou reloads embrulham o método em cascata.

## A rotação/mira do personagem não responde durante a mira

- O jogo cancela a mira se o ponto projetado na tela cair perto demais do jogador (`< ~48px`). Projete o ponto de mira a uma **distância de mundo maior** (no Keyboard Only foi preciso usar distância 18, não 5) para o offset em pixels passar do raio de cancelamento; e zere `cancelAim` explicitamente quando assumir o alvo.
- Para girar o personagem na hora: além de setar `actor.face`, ponha `actor.facing.type = 1` (FIXED) e chame `actor.updateFigureFace()` — só setar `face.x/y` não atualiza o visual imediatamente.

## Navegação de menu "anda sozinha" ao segurar a tecla

`getGamepadCursorMove` é lido todo frame. Se você sintetizar um "stick virtual" a partir de `isActive()`, o cursor caminha continuamente. **Solução:** faça o salto de cursor só na **borda** (`hasStarted()`), não no estado mantido.

## Ícones de input mudam para gamepad sem querer

Se você "finge" modo gamepad para a lógica de menu, os ícones da HUD seguem junto. Restaure o `isGamepad` real só durante a resolução do ícone (embrulhe `g_fonts.getIconFromIndex`) para os ícones ficarem estilo-teclado enquanto a navegação usa o caminho de gamepad.

## Como investigar o jogo

- O `bundle.js` **não é minificado**: `grep -n "nomeDaCoisa" terra/dist/bundle.js` acha definições e usos. Nomes de classes/métodos são estáveis entre versões.
- Tipos de tudo: `node_modules/@project-selene/api/dist/terra.d.ts` (~4600 exports) — `grep` por nome.
- DevTools do jogo: inspecione `window.__projectSelene.lets/consts/classes`. Exponha um `window.__meuMod` para chamar funções do mod manualmente.
- Logue `langID` de diálogos / valores de estado direto no `update()` para descobrir IDs e enums na prática.

## Depois de uma atualização do jogo

- Patches `json` e código que usa a API por **nome** (não por linha) geralmente sobrevivem.
- Patches `raw` que substituem arquivos inteiros do jogo **quebram** quando o jogo atualiza aquele arquivo — prefira `json` sempre que possível.
- Reteste: `Object.keys(window.__projectSelene.consts)` e os globais que seu mod usa ainda existem? Os nomes de métodos que você embrulha continuam lá?

---

Voltar ao [Índice](Home).
