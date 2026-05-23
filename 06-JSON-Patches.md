# 06 — JSON Patches (modificar dados do jogo)

Nem todo mod precisa só de código. Para mudar **opções, textos, inimigos, mapas, atributos** etc., você modifica os JSONs em `terra/data/`. O Selene faz isso via **patches** declarados no `manifest.json` (gerado a partir da pasta `assets/`).

## Os dois tipos de patch

| Tipo | Arquivo em `assets/` | O que o Selene faz |
|------|----------------------|--------------------|
| **`raw`** | `assets/<caminho>` (mesmo nome do alvo) | Substitui o arquivo-alvo inteiro pelo seu |
| **`json`** | `assets/<caminho>.json-patch` | Aplica um **JSON Patch (RFC 6902)** sobre o JSON original |

A regra (recapitulando da [página 03](03-Estrutura-de-um-Mod)): a estrutura de `assets/` espelha a de `terra/`. Um arquivo terminado em `.json-patch` vira patch `json`; qualquer outro vira `raw`.

`assets/data/database/options.json-patch` → patcheia `terra/data/database/options.json`.

> Quase sempre você quer **`json`**, não `raw`. Patch `json` só adiciona/muda o que você especifica e **sobrevive a atualizações** do jogo. Substituir o arquivo inteiro (`raw`) quebra quando o jogo atualizar aquele arquivo.

## RFC 6902 em 1 minuto

Um `.json-patch` é um **array de operações**. As que você mais usa:

```json
[
  { "op": "add",     "path": "/caminho/nova-chave", "value": { … } },
  { "op": "replace", "path": "/caminho/existente",  "value": 42 },
  { "op": "remove",  "path": "/caminho/a-remover" }
]
```

- `path` usa **`/`** para descer níveis. Para chaves com caracteres especiais, `~1` = `/` e `~0` = `~`.
- Adicionar item ao **fim de um array**: `path` termina em `/-`.
- `add` numa chave que já existe = substitui.

## Exemplo real 1 — adicionar uma opção no menu

Do **Keyboard Only**, `assets/data/database/options.json-patch` adiciona um checkbox na categoria *Accessibility*:

```json
[
  {
    "op": "add",
    "path": "/keyboard-only-enabled",
    "value": {
      "debug": false,
      "description": { "en_US": "Master switch for the Keyboard Only mod." },
      "header": { "en_US": "Keyboard Only" },
      "hidden": false,
      "label": { "en_US": "Enable Keyboard Only Mod" },
      "local": true,
      "type": { "default": true, "type": "CHECKBOX" },
      "category": "ACCESSIBILITY"
    }
  }
]
```

Campos de uma opção:

- **`type.type`**: `"CHECKBOX"` ou `"SLIDER"`.
  - Slider usa: `{ "type": "SLIDER", "default": 50, "min": 1, "max": 100, "step": 1, "decimals": 0, "suffix": { "en_US": "%" } }`.
- **`label` / `description`** — objetos de tradução (`{ "en_US": "…" }`).
- **`header`** — agrupa opções sob um título (só a primeira do grupo precisa).
- **`category`** — em qual aba aparece (`ACCESSIBILITY`, `CONTROLS`, …).
- **`local: true`** — valor salvo por máquina, não no save do jogo.

Ler no código:

```ts
import { g_options } from '@project-selene/api/terra';
const ligado = g_options.get('keyboard-only-enabled') === true;
const vel    = Number(g_options.get('keyboard-only-tank-turn-speed')); // slider 1..100
```

> Dica de robustez (do Keyboard Only): embrulhe o `get` num helper que devolve um *fallback* se a opção ainda não existir/erro:
> ```ts
> function get(key: string, fallback: any) {
>   const o: any = g_options;
>   if (!o || typeof o.get !== 'function') return fallback;
>   try { const v = o.get(key); return v ?? fallback; } catch { return fallback; }
> }
> ```

## Exemplo real 2 — adicionar textos/traduções

Do **Keyboard Only**, `assets/data/lang/gui.json-patch` adiciona rótulos de keybind e descrições no menu de controles:

```json
[
  {
    "op": "add",
    "path": "/menu/sub/options/sub/headers/sub/keyboard-only",
    "value": { "entry": { "en_US": "Keyboard Only" } }
  },
  {
    "op": "add",
    "path": "/menu/sub/options/sub/actions/sub/PC/sub/labels/sub/lockOn",
    "value": { "entry": { "en_US": "Lock-On" } }
  },
  {
    "op": "add",
    "path": "/menu/sub/options/sub/actions/sub/PC/sub/descriptions/sub/lockOn",
    "value": { "entry": { "en_US": "Locks the camera and aim onto the closest visible enemy.\n\n{c:2}Requires{c}: the Lock-On toggle." } }
  }
]
```

Note os códigos de formatação do jogo dentro do texto: `{c:3}…{c}` colore um trecho, `\n` quebra linha.

## Patch `raw` (substituição de arquivo)

Use só quando precisar trocar um arquivo inteiro (ex.: um modelo, um shader, um JSON que você reescreveu por completo). Basta colocar o arquivo em `assets/` no caminho espelhado — sem sufixo `-patch`:

```
assets/data/shader/meu-shader.glsl   →  raw  →  terra/data/shader/meu-shader.glsl
```

## Testando patches

Depois de `npm run build`, confira o `dist/unpacked/manifest.json` — os `patches` listados ali são exatamente o que o Selene vai aplicar. Se sua opção não aparece no jogo:

1. O `path` está correto? (abra o JSON original em `terra/data/...` e confira a hierarquia)
2. O arquivo está em `assets/` no caminho espelhado certo e termina em `.json-patch`?
3. O JSON do patch é válido? (um patch quebrado pode fazer o jogo falhar com "Unexpected end of JSON input")

➡️ Continue em [07 — Exemplo: Mod Simples](07-Exemplo-Mod-Simples).
