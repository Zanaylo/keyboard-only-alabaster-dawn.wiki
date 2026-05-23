# 02 — Project Selene

## O que é

Project Selene é o **mod loader** do Alabaster Dawn. Fica na pasta `selene/` da raiz do jogo. Em vez de você abrir `terra/index.html` diretamente, você abre o jogo **através do Selene** (`selene/index.html`), que então carrega o jogo com os mods aplicados.

## Como o Selene carrega um mod (fluxo real)

Lendo o `selene/main.js`, o fluxo é:

1. O Selene monta a pasta do jogo (`<game>/`) num sistema de arquivos virtual em `/fs/game/`.
2. Lê todos os arquivos `<game>/mods/*.mod.zip`. **Só carrega arquivos terminados em `.mod.zip`.**
3. Para cada zip, lê o `manifest.json` interno e monta o conteúdo do mod num caminho virtual.
4. Chama `registerPatches(modPath, manifest.patches)`:
   - Patch `raw` → substitui o arquivo-alvo pelo arquivo do mod.
   - Patch `json` → aplica um **JSON Patch (RFC 6902)** sobre o JSON original.
5. Importa o `main.js` do mod como módulo ES e chama o `export default` dele, passando o contexto do mod.
6. Escreve o `index.html` do jogo no documento e o jogo inicia — já modificado.

> **Detalhe crítico de caminhos:** o Selene **remove o prefixo `terra/`** do `patch.target` ao procurar o arquivo dentro do zip.
> `"target": "terra/dist/bundle.js"` → arquivo em `assets/dist/bundle.js`
> `"target": "terra/data/database/options.json"` → arquivo em `assets/data/database/options.json-patch`
> (Isso é tratado automaticamente pelo build do Selene — você não precisa se preocupar, mas é bom saber.)

## A peça-chave: `window.__projectSelene`

O Selene injeta no escopo global um objeto `__projectSelene` que dá acesso a **todas as variáveis internas do jogo** sem editar o `bundle.js`:

```ts
window.__projectSelene.lets      // variáveis 'let' (g_player, g_gState, INPUT_ACTIONS, …)
window.__projectSelene.consts    // variáveis 'const' (g_control, g_options, g_scene, …)
window.__projectSelene.classes   // todas as classes (Game, Entity, TerraActor, Vec3, …)
window.__projectSelene.enums     // todos os enums
window.__projectSelene.functions // funções de módulo
```

Você **não acessa isso diretamente** no dia a dia — a API `@project-selene/api` embrulha tudo isso num objeto `terra` muito mais agradável (veja [04 — API do Selene](04-API-do-Selene)). Mas entender que ele existe explica *como* a mágica acontece.

Por que isso importa: na época pré-Selene, modificar o jogo exigia editar ~13 trechos do `bundle.js` para "destravar" globais escondidos atrás de `if (XG_GAME_DEBUG)`. O `__projectSelene` torna isso desnecessário — o mod fica minúsculo e resistente a atualizações.

## Ativando e desativando mods

- **Mod ativo:** o `.mod.zip` está em `<game>/mods/` e habilitado no menu do Selene → patches aplicados + `main.js` roda.
- **Mod desativado/removido:** sem patches → `bundle.js` e os JSONs originais carregam → o jogo se comporta como vanilla.

Isso significa que um mod bem-feito é **não-destrutivo**: ele nunca toca os arquivos originais do jogo no disco; o Selene serve versões modificadas em memória.

## Modo de desenvolvimento (Dev Mod)

O Selene tem um modo de desenvolvimento que carrega o mod a partir de um **servidor local** em vez de um zip — assim você edita o código e ele recarrega sozinho (*hot reload*), sem reempacotar nada.

- `npm run watch` (no projeto do mod) sobe um servidor esbuild que serve `dist/unpacked/`.
- O Selene, em modo Dev Mod, conecta nesse servidor e recarrega o mod quando o código muda.
- A API expõe isso via `__projectSelene.devMod.hotreload()` — feito automaticamente pelo `@project-selene/api` (veja o `main.ts` da API na [página 04](04-API-do-Selene)).

A pasta `dev mods/` da raiz do jogo é onde ficam os **projetos** de mod (código-fonte TypeScript, `node_modules`, etc.). A pasta `mods/` é onde ficam os mods **empacotados** prontos para distribuir.

➡️ Continue em [03 — Estrutura de um Mod](03-Estrutura-de-um-Mod).
