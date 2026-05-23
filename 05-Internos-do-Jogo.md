# 05 — Internos do Jogo

Esta é a página de referência dos objetos do jogo que você vai usar nos mods. Tudo aqui vem de `@project-selene/api/terra` (importe o que precisar) ou de `terra.X`.

## Variáveis globais (singletons `g_*`)

| Global | O que é | Uso típico |
|--------|---------|------------|
| `g_player` | `PlayerModel` — o jogador | `g_player.entity`, `g_player.aiming`, `g_player.camera`, `g_player.inventory`, `g_player.combat` |
| `g_playerTargets` | Registro de alvos miráveis | `currentTarget`, `entries[]`, `updateTarget(...)` |
| `g_scene` | Gerenciador de cena | `g_scene.isRunning()`, `isMenu()`, `isTitle()` |
| `g_options` | Gerenciador de opções | `g_options.get('chave')`, `g_options.setDebug('flag', true)` |
| `g_control` | Wrapper de input | `g_control.getMoveDir(...)`, `mouseAiming()`, `menuConfirm()` |
| `g_input` | Gerenciador de teclado/gamepad/mouse | `g_input.bindings.actions.get('dash').isActive()`, `isGamepad()` |
| `INPUT_ACTIONS` | Mapa de ações | `INPUT_ACTIONS['interact'].isActive()` |
| `g_gState` | Estado do jogo/mundo atual | `addEntity(ent, ...)`, bounds da câmera |
| `g_gui` | Gerenciador de UI | telas/menus ativos |
| `g_fonts` | Sistema de fontes/ícones | ícones de input na HUD |
| `g_mapInteract` | Objetos interagíveis | NPCs, baús, gatilhos |
| `g_scene`/`g_system` | Tick/loop | `terra.g_system.tick.real`, `repeatUpdate` |
| `g_triRenderer` | Renderer 3D | projetar mundo→tela: `perspectiveView.getScreenPointFromWorldPoint(world, dest)` |
| `g_enemies` | Banco de inimigos | `g_enemies.get('start-ball')` |
| `g_party` | Membros de party | `addPartyMember(m)`, `hasPartyMember(id)` |

Todos importáveis: `import { g_player, g_scene, g_options /* … */ } from '@project-selene/api/terra';`

## Classes-chave

### `Game`
O loop. Injete e sobrescreva `update()`. Roda todo frame enquanto o jogo está vivo.

```ts
class M extends Injectable(Game) {
  update() { const r = super.update(); /* sua lógica */ return r; }
}
```

### `System`
Sistema base. `setWindowFocus(focusLost: boolean)` é chamado quando a janela ganha/perde foco. `terra.g_system.tick.real` = delta time real; `terra.g_system.repeatUpdate` indica frames repetidos (pular lógica neles).

### `Entity` / `TerraActor`
Entidades do mundo. Um ator tem:

- `actor.face` — vetor de direção que o personagem encara (`Vec2`-like).
- `actor.setFace(dir, immediate?)` — vira o ator.
- `actor.facing.type` — `0` = MOVE_DIR (segue movimento), `1` = FIXED (travado).
- `actor.doJump(x, y, z)` — pula (usado pelo Jetpack).
- `actor.move` — física: `move.accelDir`, `move.acceleration`, `move.vel`.
- `core.pos` / `core.setPos(vec)` — posição no mundo.

Criar uma entidade nova (ex.: spawnar inimigo — do mod Keyboard Only):

```ts
import { TerraActor, EnemySpawn, Vec3, g_enemies } from '@project-selene/api/terra';

const ent: any = new (TerraActor as any)();
ent.core.setPos(/* Vec3 */);
ent.setEnemySpawn(new (EnemySpawn as any)({ enemyType: 'FOE:start.ball', face: 'SOUTH' }), 0, 0, false);
g_player.entity.core.gState.addEntity(ent, false);
```

### `PlayerModel` (`g_player`)
- `g_player.entity` → a entidade do jogador (`.actor`, `.core`, `.player`/`PlayerCmp`).
- `g_player.aiming` → `PlayerAiming`: `playerAimDir`, `aimDir`, `aimFacingDir`, `aimScreenPos`, `setCursorPos(x,y,moveDir)`, `active`.
- `g_player.camera` → câmera: `camera.state.setOffset(x, y, z, duration)` desloca a câmera relativa ao jogador.
- `g_player.inventory` → `addAllItems()`, `addItem(key, qty, skipHUD)`.
- `g_player.combat` → skill trees, `getSkillTree(key)`.
- `g_player.setCoreAll(true)` → destrava todos os "cores" do personagem.

### `PlayerCmp` (`g_player.entity.player`)
A "mente" do jogador. Campos/métodos úteis vistos no bundle:
- `controlDir` — direção de controle (`Vec2`-like, use `.setC(x, y)`).
- `state` — estado atual (ver `PLAYER_STATE` abaixo).
- `playerAction` — ação atual (ataque, throw, …) ou `null`.
- `inputBuffer.chargeMove` — `true` durante o "carregar" de uma Combat Art que se move (ex.: Vapor Thrust).
- `startMeleeAction(weapon, node)` — inicia uma ação de melee.

### `Vec2` / `Vec3`
Vetores baseados em gl-matrix. ⚠️ **`vec.set(outro)` espera `outro.v` (interno gl-matrix)** — passar `{x,y}` falha **silenciosamente**. Use **`vec.setC(x, y)`** (componentes crus) ou `vec.setZero()`.

## Enums importantes

```ts
PLAYER_STATE = {
  REGULAR: 0, AIMING: 1, BLOCKED: 2, GUARD: 3, ITEM_USE: 4, SPECIAL: 5, PULL: 6
}

COMBATANT_STATE = { ALIVE: 0, KILL_HIT: 1, DYING: 2, DEAD: 3 }
// entidade está "viva" só quando combatant.state === 0

ACTOR_FACING = { MOVE_DIR: 0, FIXED: 1 }
```

Acesse enums tipados pelo import, ou via `terra.NOME_DO_ENUM`.

## O pipeline de input (por frame)

Entender essa ordem é essencial para mods de combate/mira:

1. `aiming.preAimAdjust()` define `playerStartPos`.
2. (PC, arma à distância) `input.aiming = mouseAiming()`.
3. `aiming.setCursorPos(mouseX, mouseY, moveDir)` define `aimScreenPos`, `playerAimDir`, `aimDir` e o crosshair.
4. `aiming.updateTarget(...)` → `g_playerTargets.updateTarget(...)` escolhe o auto-alvo.
5. `currentAimPos.set(bestPos)`; `aimFacingDir = currentAimPos − playerPos`.
6. Máquina de estados: se `state == AIMING`, `actor.setFace(aimFacingDir)` vira o personagem; movimento desacelera.
7. No soltar do tiro: `mouseAimEnded()` → dispara na direção mirada.

Durante uma **Combat Art** que se move: a engine lê `player.controlDir` **a cada frame** e gira o ator em direção a ele, limitado por uma taxa `rotate` definida no JSON do golpe. Quem quer redirecionar o golpe sobrescreve `controlDir` todo frame (ver Keyboard Only).

## Como achar mais coisas

O `bundle.js` **não é minificado**. Para descobrir uma API:

```bash
# procurar onde algo é definido/usado
grep -n "addAllItems" terra/dist/bundle.js
grep -n "class PlayerAiming" terra/dist/bundle.js
```

E os tipos: `dev mods/<seu-mod>/node_modules/@project-selene/api/dist/terra.d.ts` lista **todos** os exports (~4600). `grep` nele para achar nomes.

➡️ Continue em [06 — JSON Patches](06-JSON-Patches).
