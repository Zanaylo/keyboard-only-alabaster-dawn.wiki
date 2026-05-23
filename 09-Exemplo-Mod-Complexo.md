# 09 — Exemplo: Mod Complexo (Keyboard Only)

O **Keyboard Only** é um mod grande e real: torna o jogo 100% jogável só com teclado (lock-on estilo Devil May Cry, aim stance tank, navegação por teclado nos menus, interação sem mouse, etc.). Ele mostra como **escalar** a arquitetura quando um mod cresce.

> Código-fonte: `dev mods/keyboard-only/`. Esta página é um tour pela arquitetura, não um passo a passo.

## Arquitetura em features

```
src/
├── main.ts                   ← entry point + loop + listeners globais
├── pack.ts                   ← script que empacota o .mod.zip
├── options.ts                ← acessores tipados das opções (g_options.get com fallback)
├── utils/                    ← helpers reutilizáveis
│   ├── input.ts  player.ts  vec.ts
├── input/
│   └── register-actions.ts   ← registra keybinds nativos no menu do jogo
└── features/                 ← UMA PASTA POR FEATURE
    ├── lock-on/              ← lock-on + override de mira + câmera + busca de inimigos
    ├── tank-aim/             ← aim stance
    ├── combat-art/           ← redirecionar Combat Arts (Vapor Thrust)
    ├── interact/             ← interagir sem mouse
    ├── menu-nav/             ← navegação por teclado nas skill trees
    ├── keyboard-only/        ← modo twin-stick
    └── training/             ← comando de console train()
```

Princípio: **cada feature é isolada numa pasta**, com seus próprios hooks de instalar/desinstalar. `main.ts` só **orquestra**. `utils/` e `options.ts` são compartilhados.

## O `main.ts`: orquestrador

```ts
class KeyboardOnlyLockOn extends Injectable(Game) {
    update() {
        try {
            for (const ensure of ENSURE_HOOKS) ensure();   // instala hooks (idempotente)
            preTickKbOnly();
            if (g_scene?.isRunning?.()) {
                preTickCombatArtRedirect();
                preTickTankAim();
            }
            tickSkillTreeNav();
        } catch (err) { /* … */ }

        const r = super.update();                            // jogo roda aqui

        try {
            if (g_scene?.isRunning?.()) { tickLockOn(); tickTankAim(); }
        } catch (err) { /* … */ }
        return r;
    }
}

export default function main(mod: Mod) {
    mod.inject(KeyboardOnlyLockOn);
    installInput();          // listeners de teclado no window
    installKbOnlyInput();
}

export function unload() {
    uninstallInput(); uninstallKbOnlyInput();
    uninstallUpdateTargetHook(); uninstallSetCursorPosWrap();
    /* … desinstala TUDO … */
    clearLock();
}
```

Padrões reutilizáveis aqui:

### 1. "pre-tick" vs "post-tick"
Lógica que precisa rodar **antes** do update do jogo (ex.: forçar `controlDir` antes da engine ler) vai antes do `super.update()`. Lógica que reage ao resultado vai depois. Esse "sanduíche" em torno do `super.update()` é a chave de mods de combate.

### 2. `ENSURE_HOOKS` — instalação idempotente
```ts
const ENSURE_HOOKS = [ ensureCustomActionsRegistered, ensureCombatArtFaceWrap, … ];
for (const ensure of ENSURE_HOOKS) ensure();
```
Cada `ensureX()` instala seu hook **só uma vez** (guarda um flag interno e retorna cedo nas próximas). Chamados todo frame porque alguns alvos (singletons do jogo) só existem **depois** do boot — o `ensure` tenta de novo até conseguir.

### 3. `try/catch` no loop
Um erro num frame não pode matar o jogo inteiro. Cada fase do tick é protegida.

### 4. Input por evento de `window`, não por polling
```ts
window.addEventListener('keydown', keydownHandler);
```
O Keyboard Only escuta `keydown` direto no `window` (e casa `e.code` contra os keybinds nativos). Motivo: o jogo limpa o estado `started`/`ended` das ações no fim do tick dele; se o mod fizer polling de `hasStarted()` no tick dele, perde eventos. Eventos de DOM são confiáveis e respeitam rebind.

## Monkey-patch de métodos não-injetáveis

Nem tudo é uma classe `Injectable`. Para sobrescrever um método de um **singleton** (ex.: `g_playerTargets.updateTarget`), o padrão é guardar o original e restaurar no unload:

```ts
let original: any = null, owner: any = null, installed = false;

export function ensureUpdateTargetHook(): boolean {
    if (installed) return true;
    const pT: any = g_playerTargets;
    if (typeof pT?.updateTarget !== 'function') return false;   // ainda não bootou → tenta depois

    original = pT.updateTarget.bind(pT);
    owner = pT;
    pT.updateTarget = function (...args: any[]) {
        if (lockState.entity && /* condição */) { /* comportamento custom */ return false; }
        return original(...args);                                // fallback ao original
    };
    installed = true;
    return true;
}

export function uninstallUpdateTargetHook(): void {
    if (installed && owner && original) owner.updateTarget = original;
    original = owner = null; installed = false;
}
```

Para sobrescrever um método de **protótipo** de classe do jogo (afeta todas as instâncias), o padrão é o mesmo, mas em `Classe.prototype.metodo`, com um flag no protótipo para não embrulhar duas vezes:

```ts
const proto: any = (PlayerCmp as any)?.prototype;
if (proto.__keyboardOnlyMeleeWrapped) { return true; }
const orig = proto.startMeleeAction;
proto.startMeleeAction = function (this: any, weapon: any, node: any) {
    const result = orig.call(this, weapon, node);
    if (lockState.entity) { /* redireciona controlDir */ }
    return result;
};
proto.__keyboardOnlyMeleeWrapped = true;
```

## Estado compartilhado entre features

Cada feature exporta um objeto de estado mutável e funções que o manipulam — outras features importam só o que precisam:

```ts
// lock-on/lock-on.ts
export const lockState = { active:false, entity:null, entry:null, /* … */ };

// tank-aim/tank-aim.ts
export const tankState = { active:false, held:false, smoothAimDir:{x:1,y:0}, /* … */ };
```

`combat-art.ts` importa `lockState` e `tankState` e o `smoothAimDir` lerpado para redirecionar uma Combat Art (Vapor Thrust) com a velocidade configurada. Isso mostra **composição entre features** sem acoplamento forte: cada uma dona do seu estado, lendo o estado das outras via import explícito.

## Acessores de opção com fallback (`options.ts`)

```ts
function get(key: string, fallback: any): any {
    const opts: any = g_options;
    if (!opts || typeof opts.get !== 'function') return fallback;
    try { const v = opts.get(key); return v ?? fallback; } catch { return fallback; }
}
export function isModEnabled() { return get('keyboard-only-enabled', true) === true; }
export function getTankTurnSpeed() {
    return (Number(get('keyboard-only-tank-turn-speed', 45)) / 100) * 10; // % → rad/s
}
```
Centralizar leitura de opção num módulo evita repetição e protege contra a opção ainda não existir. Sliders são guardados como % (1–100) e convertidos para a unidade interna num único lugar.

## API de debug no console

```ts
(globalThis as any).__keyboardOnly = {
    state: lockState, tank: tankState,
    cycle: requestCycle, unlock: clearLock,
    train: enterTrainingMode, /* … */
};
```
Expor um objeto no `globalThis` te dá um **painel de debug** no DevTools (`window.__keyboardOnly.train()`). Essencial para um mod grande.

## Patches de dados que acompanham o código

O Keyboard Only não é só código — ele tem `assets/data/database/options.json-patch` (adiciona as opções) e `assets/data/lang/gui.json-patch` (textos dos keybinds). Código + dados andam juntos: a feature lê a opção que o patch criou. Veja [06 — JSON Patches](06-JSON-Patches).

## Resumo dos padrões de um mod grande

| Padrão | Para quê |
|--------|----------|
| Uma pasta por feature | Isolamento, fácil ligar/desligar |
| `ensureX()` idempotente, chamado no loop | Instalar hooks só quando o alvo existir |
| Sanduíche pre-tick / `super.update()` / post-tick | Controlar o que a engine lê vs. reagir ao resultado |
| Monkey-patch com original guardado | Sobrescrever singletons/protótipos não-injetáveis |
| Estado exportado por feature | Composição sem acoplamento |
| `options.ts` central com fallback | Robustez contra opção ausente |
| `__nome` no `globalThis` | Debug pelo console |
| `unload()` que desfaz tudo | Sobreviver a hot reload |

➡️ Continue em [10 — Receitas](10-Receitas).
