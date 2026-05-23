# 07 — Exemplo: Mod Simples (Jetpack)

O mod **Jetpack** é o "Hello World" do modding Selene. Ele faz o personagem dar um pulo enquanto a tecla de *dash* estiver pressionada. O código inteiro tem **12 linhas**.

## O código completo

`src/main.ts`:

```ts
import { Injectable, Mod, terra } from '@project-selene/api';
import { Game, g_player } from '@project-selene/api/terra';

class Jetpack extends Injectable(Game) {
    update() {
        if (terra.g_input.bindings.actions.get('dash').isActive()) {
            g_player.entity.actor.doJump(10, 10, 10);
        }
        return super.update();
    }
}

export default function main(mod: Mod) {
    mod.inject(Jetpack);
}
```

## Dissecando linha por linha

```ts
import { Injectable, Mod, terra } from '@project-selene/api';
import { Game, g_player } from '@project-selene/api/terra';
```
Importa a ferramenta de injeção (`Injectable`), o tipo do contexto (`Mod`), o proxy de acesso dinâmico (`terra`), e do lado do jogo: a classe `Game` (o loop) e o singleton `g_player`.

```ts
class Jetpack extends Injectable(Game) {
```
Cria uma subclasse injetável de `Game`. A partir de agora, todo `update()` do jogo passa pelo nosso.

```ts
    update() {
        if (terra.g_input.bindings.actions.get('dash').isActive()) {
            g_player.entity.actor.doJump(10, 10, 10);
        }
        return super.update();
    }
```
Todo frame:
- Pega a ação `'dash'` do mapa de bindings e pergunta se está **ativa** (tecla pressionada).
- Se sim, chama `doJump(x, y, z)` no ator do jogador — um impulso de pulo.
- `return super.update()` — **roda o update original do jogo**. Sem isso, o jogo congela. Sempre chame o `super`.

```ts
export default function main(mod: Mod) {
    mod.inject(Jetpack);
}
```
O ponto de entrada. Quando o Selene carrega o mod, ele chama isso, e nós ativamos a injeção.

## Lições deste exemplo

1. **`Injectable(Game)` + `update()` é o padrão nº 1.** A maioria dos mods de gameplay começa assim.
2. **Sempre `return super.update()`.** Você está *interceptando*, não substituindo.
3. **Acessar input:** `terra.g_input.bindings.actions.get('<ação>').isActive()`. Outros métodos da ação: `.hasStarted()` (borda de pressionar), `.hasEnded()` (borda de soltar), `.isActive()` (mantido).
4. **`g_player.entity.actor`** é o caminho para o corpo físico do jogador.
5. **Não precisa de `assets/` nem de patches** — esse mod é 100% código.

## Como rodar este mod do zero

```bash
# 1. dentro de dev mods/, crie a pasta e entre nela
mkdir meu-jetpack && cd meu-jetpack

# 2. package.json (copie o do capítulo 03 e ajuste o "name")

# 3. instale
npm install @project-selene/api typescript

# 4. gere um id único
npx project-selene-set-id

# 5. crie src/main.ts com o código acima

# 6. desenvolvimento com hot reload
npm run watch
#    → abra o jogo pelo Selene em modo Dev Mod

# 7. quando estiver pronto, build de produção
npm run build
#    → empacote dist/unpacked/ num .mod.zip e jogue em <game>/mods/
```

## Variações para praticar

- Pular só na **borda** da tecla: troque `isActive()` por `hasStarted()`.
- Limitar a altura: conte frames desde `hasStarted()` e pare de chamar `doJump` após N.
- Outra tecla: troque `'dash'` por `'jump'`, `'interact'`, etc. (veja nomes de ações com `Object.keys(terra.INPUT_ACTIONS)` no console).

➡️ Continue em [08 — Exemplo: Mod Intermediário](08-Exemplo-Mod-Intermediario).
