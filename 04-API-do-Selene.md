# 04 — API do Selene (`@project-selene/api`)

A API tem **dois pontos de import**:

```ts
import { Injectable, Mod, terra, IsDevelopment } from '@project-selene/api';
import { Game, g_player, Vec3, /* … */ } from '@project-selene/api/terra';
```

- **`@project-selene/api`** → utilitários do mod: `terra`, `Injectable`, `Mod`, `IsDevelopment`.
- **`@project-selene/api/terra`** → **tudo do jogo** (classes, globais, enums) com tipos. São ~4600 exports.

## O ponto de entrada do mod

Todo mod exporta uma função `default` que recebe o objeto `Mod`. Opcionalmente, exporta `unload()`.

```ts
import { Mod } from '@project-selene/api';

export default function main(mod: Mod) {
    // chamado quando o mod carrega
}

export function unload() {
    // chamado quando o mod é desativado/recarregado — desfaça seus hooks aqui
}
```

A interface `Mod`:

```ts
interface Mod {
    inject(clazz): void;   // ativa uma classe Injectable
    uninject(): void;      // remove todas as injeções deste mod
}
```

## `terra` — acesso aos internos do jogo

`terra` é um **Proxy** sobre o `window.__projectSelene`. Ler `terra.X` busca, nesta ordem: classes → consts → lets → enums. Escrever `terra.X = v` funciona para variáveis `let`.

```ts
import { terra } from '@project-selene/api';

terra.g_player          // a instância PlayerModel (era um 'let' interno)
terra.g_options.get('some-option')
terra.INPUT_ACTIONS     // mapa de ações de input
```

Na prática, prefira o **import nomeado tipado** de `@project-selene/api/terra`, que é equivalente mas com autocomplete:

```ts
import { g_player, g_options, g_scene } from '@project-selene/api/terra';
```

Use o `terra.X` dinâmico quando o símbolo não estiver nos tipos ou quando precisar de acesso tardio/condicional.

> **Importante:** muitos globais são "getters preguiçosos" — só existem depois que o jogo bootou. Acessar `g_player` cedo demais pode dar `null`. O padrão é checar dentro de um `update()` (que só roda com o jogo vivo) — veja `Injectable` abaixo.

## `Injectable` — sobrescrever classes do jogo

Esta é a ferramenta mais poderosa. `Injectable(ClasseDoJogo)` devolve uma subclasse "injetável". Você estende ela, sobrescreve os métodos que quer, chama `super.metodo()` para preservar o comportamento original, e registra com `mod.inject(...)`.

```ts
import { Injectable, Mod } from '@project-selene/api';
import { Game } from '@project-selene/api/terra';

class MeuMod extends Injectable(Game) {
    update() {
        // roda ANTES do update original
        const r = super.update();   // comportamento original do jogo
        // roda DEPOIS do update original
        return r;
    }
}

export default function main(mod: Mod) {
    mod.inject(MeuMod);
}
```

Como funciona por baixo (do `inject.ts` da API): `Injectable` cria `class extends clazz {}` e marca com um símbolo (`result[__projectSelene.symbol] = 'injected'`). O `mod.inject()` registra essa subclasse na camada de injeção do Selene, que faz toda instância da classe original passar a usar seus overrides.

Você pode injetar **várias** classes (o mod `Timer` injeta `Game`, `System` e `ShowOptionDialogStep`):

```ts
export default function main(mod: Mod) {
    mod.inject(Timer);
    mod.inject(FocusTracker);
    mod.inject(StartTracker);
}
```

### Classes comumente injetadas

| Classe | Método útil | Quando |
|--------|-------------|--------|
| `Game` | `update()` | Loop principal — roda todo frame. O lugar nº 1 para lógica contínua. |
| `System` | `setWindowFocus(lost)` | Detectar foco/desfoco da janela |
| `ShowOptionDialogStep` | `start()`, `getNext()` | Reagir a diálogos/escolhas específicas |
| `PlayerCmp` | `startMeleeAction()`, … | Interceptar ações do jogador |

> Para sobrescrever métodos de objetos que **não são classes injetáveis** (ex.: um método de uma instância singleton como `g_playerTargets.updateTarget`), você faz *monkey-patch* manual guardando o original e restaurando no `unload()`. Veja [09 — Mod Complexo](09-Exemplo-Mod-Complexo) e [10 — Receitas](10-Receitas).

## `IsDevelopment` e hot reload

```ts
import { IsDevelopment } from '@project-selene/api';
if (IsDevelopment) { /* só em npm run watch */ }
```

O próprio `main.ts` da API usa isso para ligar o hot reload em modo dev:

```ts
DROP_IN_PROD: if (IsDevelopment) {
    const watcher = reloadAssetsOnChange();
    waitForCodeChange().then(() => {
        watcher.close();
        __projectSelene.devMod.hotreload();
    });
}
```

O rótulo `DROP_IN_PROD:` é removido no build de produção (`dropLabels: ['DROP_IN_PROD']`), então esse código **não vai** para o mod final. Você não precisa fazer nada — só saiba que `npm run watch` te dá recarga automática.

## Ciclo de vida resumido

```
Selene carrega o mod
   └─ import('main.js').default(mod)
         └─ você chama mod.inject(...) e instala hooks
   ... jogo roda, seus overrides de update() rodam todo frame ...
Mod desativado / hot reload
   └─ export unload()  ← desfaça TUDO que você instalou
```

➡️ Continue em [05 — Internos do Jogo](05-Internos-do-Jogo).
