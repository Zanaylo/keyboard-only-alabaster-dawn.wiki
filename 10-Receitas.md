# 10 — Receitas

Trechos prontos para tarefas comuns. Copie, adapte, teste.

## Esqueleto de um mod novo

```ts
import { Injectable, Mod } from '@project-selene/api';
import { Game, g_scene } from '@project-selene/api/terra';

class MeuMod extends Injectable(Game) {
    update() {
        if (g_scene?.isRunning?.()) {
            // sua lógica de gameplay aqui
        }
        return super.update();
    }
}

export default function main(mod: Mod) { mod.inject(MeuMod); }
export function unload() { /* desfaça hooks aqui */ }
```

## Ler input

```ts
import { terra } from '@project-selene/api';
const dash = terra.g_input.bindings.actions.get('dash');
dash.hasStarted();  // borda: acabou de pressionar
dash.isActive();    // mantido pressionado
dash.hasEnded();    // borda: acabou de soltar

// listar todas as ações disponíveis (rode no console):
Object.keys(terra.INPUT_ACTIONS);
```

## Escutar tecla via DOM (mais confiável p/ ações de uma vez)

```ts
let handler: ((e: KeyboardEvent) => void) | null = null;

function installInput() {
    handler = (e: KeyboardEvent) => {
        const t = e.target as HTMLElement | null;
        if (t && (t.tagName === 'INPUT' || t.tagName === 'TEXTAREA' || t.isContentEditable)) return;
        if (e.code === 'KeyP' && !e.repeat) { /* faça algo */ }
    };
    window.addEventListener('keydown', handler);
}
function uninstallInput() {
    if (handler) window.removeEventListener('keydown', handler);
    handler = null;
}
```

## Ler/usar uma opção do menu

```ts
import { g_options } from '@project-selene/api/terra';

function opt(key: string, fallback: any) {
    const o: any = g_options;
    if (!o || typeof o.get !== 'function') return fallback;
    try { const v = o.get(key); return v ?? fallback; } catch { return fallback; }
}
const ligado = opt('meu-mod-enabled', true) === true;
```
(Lembre de adicionar a opção via `assets/data/database/options.json-patch` — ver [06](06-JSON-Patches).)

## Monkey-patch de um método de singleton

```ts
let orig: any = null, owner: any = null, on = false;

export function ensureHook(): boolean {
    if (on) return true;
    const obj: any = /* o singleton, ex.: */ (window as any).__projectSelene?.consts?.g_mapInteract;
    if (typeof obj?.onPreUpdate !== 'function') return false;  // ainda não existe
    orig = obj.onPreUpdate.bind(obj);
    owner = obj;
    obj.onPreUpdate = function (...a: any[]) { /* custom */ return orig(...a); };
    on = true;
    return true;
}
export function uninstallHook() {
    if (on && owner && orig) owner.onPreUpdate = orig;
    orig = owner = null; on = false;
}
```
Chame `ensureHook()` todo frame no `update()` (idempotente) e `uninstallHook()` no `unload()`.

## Monkey-patch de método de protótipo (todas as instâncias)

```ts
import { PlayerCmp } from '@project-selene/api/terra';

const proto: any = (PlayerCmp as any)?.prototype;
if (proto && typeof proto.startMeleeAction === 'function' && !proto.__meuWrap) {
    const orig = proto.startMeleeAction;
    proto.startMeleeAction = function (this: any, w: any, n: any) {
        const r = orig.call(this, w, n);
        /* sua lógica pós-ação */
        return r;
    };
    proto.__meuWrap = true;
}
```

## Mexer no jogador

```ts
import { g_player } from '@project-selene/api/terra';

g_player.entity.actor.doJump(10, 10, 10);              // pular
g_player.entity.actor.setFace(dirVec, true);           // virar (immediate)
g_player.camera.state.setOffset(dx, dy, 0, 0.2);       // deslocar câmera (duração 0.2s)
g_player.inventory.addAllItems();                      // todos os itens
g_player.setCoreAll(true);                             // destravar cores
```

## Vetores (cuidado!)

```ts
import { Vec3 } from '@project-selene/api/terra';
const v: any = new (Vec3 as any)();
v.setC(x, y, z);        // ✅ componentes crus
v.setZero();            // ✅ zera
// v.set({x,y,z})       // ❌ falha silenciosa — espera .v interno do gl-matrix
```

Ler um vetor do jogo de forma segura:
```ts
function readVec(v: any) {
    if (!v) return null;
    return { x: v.x ?? v.v?.[0] ?? 0, y: v.y ?? v.v?.[1] ?? 0, z: v.z ?? v.v?.[2] ?? 0 };
}
```

## Projetar mundo → tela

```ts
import { terra } from '@project-selene/api';
const r = (terra as any).g_triRenderer;
const dest: any = {};
r.perspectiveView.getScreenPointFromWorldPoint(worldVec3, dest); // dest.x, dest.y em pixels
```

## Spawnar um inimigo

```ts
import { TerraActor, EnemySpawn, Vec3, g_enemies } from '@project-selene/api/terra';
import { g_player } from '@project-selene/api/terra';

function spawn(key = 'start-ball') {
    if (!(g_enemies as any).get?.(key)) return false;
    // chave do banco usa '-'; o formato FOE usa '.' no 1º separador:
    const foe = 'FOE:' + key.replace('-', '.');
    const e: any = new (TerraActor as any)();
    const p = g_player.entity.core.pos;
    const v: any = new (Vec3 as any)(); v.setC(p.x + 3, p.y, p.z);
    e.core.setPos(v);
    e.setEnemySpawn(new (EnemySpawn as any)({ enemyType: foe, face: 'SOUTH', autoAggro: 'DISABLED' }), 0, 0, false);
    e.enemy?.setPassive?.(2); // 2 = parado
    g_player.entity.core.gState.addEntity(e, false);
    return true;
}
```

## Detectar estado do jogo

```ts
import { g_scene } from '@project-selene/api/terra';
g_scene.isRunning();  // jogando (gameplay ativo)
g_scene.isMenu();     // num menu
g_scene.isTitle();    // tela de título
```

## Delta time correto (acumular tempo)

```ts
import { terra } from '@project-selene/api';
if (!terra.g_system.repeatUpdate) {        // pula frames repetidos
    tempo += terra.g_system.tick.real;     // delta real em segundos
}
```
Para hooks que precisam de dt próprio: `const dt = Math.min(0.1, (performance.now() - last) / 1000)`.

## Painel de debug no console

```ts
(globalThis as any).__meuMod = {
    estado: meuEstado,
    fazerAlgo: () => { /* … */ },
};
// no DevTools do jogo:  window.__meuMod.fazerAlgo()
```

## Usar módulos do Node.js

```ts
import type net from 'net';
const netMod: typeof net = (window as any)['require']('net');
const sock = netMod.connect(12347, '127.0.0.1');
// também: (window as any)['require']('fs'), 'http', 'child_process', …
```

➡️ Continue em [11 — Solução de Problemas](11-Solucao-de-Problemas).
