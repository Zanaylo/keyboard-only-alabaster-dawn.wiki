# 08 — Exemplo: Mod Intermediário (Timer)

O mod **Timer** envia o tempo de jogo para o **LiveSplit** (programa de cronometragem para speedrunners) via socket TCP. Ele mostra três técnicas além do básico:

1. **Injetar várias classes** diferentes (`Game`, `System`, `ShowOptionDialogStep`).
2. **Usar módulos do Node.js** (`require('net')`) — possível porque o jogo roda em NW.js.
3. **Separar responsabilidades** em mais de um arquivo (`main.ts` + `connection.ts`).

## `src/main.ts`

```ts
import { Injectable, Mod, terra } from '@project-selene/api';
import { g_scene, Game, ShowOptionDialogStep, System } from '@project-selene/api/terra';
import { Connection } from './connection';

const connection = new Connection();
let lastPaused = true;
let time = 0;

class Timer extends Injectable(Game) {
    update() {
        super.update();
        if (!terra.g_system.repeatUpdate) {
            const paused = !g_scene.isRunning() && !g_scene.isMenu() && !g_scene.isTitle();
            if (paused !== lastPaused) {
                lastPaused = paused;
                connection.sendPaused(paused);
            }
            if (!paused) {
                time += terra.g_system.tick.real;
                connection.sendIgt(time);
            }
        }
    }
}

class FocusTracker extends Injectable(System) {
    setWindowFocus(focusLost: boolean) {
        if (focusLost && !this.focusLostIgnore) {
            connection.sendPaused(true);
        } else {
            connection.sendPaused(!g_scene.isRunning() && !g_scene.isMenu() && !g_scene.isTitle());
        }
        super.setWindowFocus(focusLost);
    }
}

class StartTracker extends Injectable(ShowOptionDialogStep) {
    start(...args: unknown[]) {
        if (this.message.langID === 291) connection.sendSplit();
        super.start(...args);
    }
    getNext(...args: unknown[]) {
        if (this.message.langID === 15) { connection.sendStart(); time = 0; }
        return super.getNext(...args);
    }
}

export default function main(mod: Mod) {
    mod.inject(Timer);
    mod.inject(FocusTracker);
    mod.inject(StartTracker);
    connection.connect(
        () => console.log('[timer] Connected to LiveSplit'),
        () => console.log('[timer] Disconnected from LiveSplit')
    );
}

export function unload() {
    connection.disconnect();
}
```

## O que aprender aqui

### 1. Estado fora da classe
`lastPaused` e `time` são `let` no escopo do módulo. Como o Selene importa o `main.js` uma vez, esse estado persiste entre frames. É o jeito simples de guardar estado de mod.

### 2. `repeatUpdate` — evite contar frames duplicados
```ts
if (!terra.g_system.repeatUpdate) { … }
```
A engine às vezes repete o `update()` no mesmo tick (catch-up). Para lógica que **acumula** (como tempo), pule os frames repetidos, senão o tempo corre rápido demais. Use `terra.g_system.tick.real` como delta.

### 3. Detectar pausa por estado de cena
```ts
const paused = !g_scene.isRunning() && !g_scene.isMenu() && !g_scene.isTitle();
```
`g_scene` te diz em que "modo" o jogo está. Combine os predicados para inferir situações (aqui: "não está jogando, nem em menu, nem no título" = pausado/transição).

### 4. Injetar `System` para foco de janela
`FocusTracker extends Injectable(System)` sobrescreve `setWindowFocus(focusLost)` — chamado quando o jogador sai/volta da janela. Útil para pausar lógica, cronômetros, rede.

### 5. Reagir a diálogos específicos com `ShowOptionDialogStep`
`StartTracker` observa diálogos pelo `this.message.langID`. IDs específicos (`291`, `15`) correspondem a momentos do jogo (fim de trecho / início de run). É assim que você "engancha" em **eventos narrativos** sem caçar no loop.

> Como achar o `langID` certo? Procure o texto em `terra/data/lang/gui.json` / `terra/data/locale/` e veja o id associado, ou logue `this.message.langID` no `start()` durante o jogo.

### 6. Usar Node.js dentro do jogo — `src/connection.ts`

```ts
import type net from 'net';

export class Connection {
    private readonly net: typeof net = window["require"]('net');
    private livesplit: net.Socket | null = null;

    connect(onconnect?: () => void, ondisconnect?: () => void) {
        this.livesplit = this.net.connect(12347, '127.0.0.1');
        this.livesplit.on('connect', () => onconnect?.());
        this.livesplit.on('disconnect', () => this.connect());
        this.livesplit.on('error', (...e) => console.error(...e));
    }
    disconnect() { this.livesplit?.resetAndDestroy(); this.livesplit = null; }

    sendIgt(value: number) {
        if (!this.livesplit?.writable) return;
        this.livesplit.write('3'); this.livesplit.write(value.toString()); this.livesplit.write('\n');
    }
    // sendStart / sendSplit / sendPaused … (mesma ideia)
}
```

Pontos:
- **`window["require"]('net')`** — acessa o `require` do Node.js que o NW.js expõe no `window`. Use `window["require"]` (com colchetes) para o TypeScript não confundir com o `require` de bundler. Importe o **tipo** com `import type net from 'net'` (some no build, dá autocomplete).
- Com isso você tem `net`, `fs`, `http`, `child_process`, etc. — o jogo é um app Node completo.
- A dependência `@types/node` no `package.json` é só para os tipos.

### 7. `unload()` que limpa recursos
```ts
export function unload() { connection.disconnect(); }
```
Como esse mod abre um socket, ele **fecha** no `unload()`. Regra de ouro: tudo que você abre/instala/engancha, desfaça aqui — senão o hot reload acumula sockets/listeners.

➡️ Continue em [09 — Exemplo: Mod Complexo](09-Exemplo-Mod-Complexo).
