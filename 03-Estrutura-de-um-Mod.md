# 03 — Estrutura de um Mod

## Esqueleto mínimo de um projeto

Um projeto de mod Selene em desenvolvimento (dentro de `dev mods/`) tem esta cara:

```
meu-mod/
├── package.json          ← metadados + scripts + config project-selene
├── tsconfig.json         ← config do TypeScript
├── src/
│   └── main.ts           ← ponto de entrada (OBRIGATÓRIO neste caminho)
├── assets/               ← (opcional) patches de dados do jogo
│   └── data/database/options.json-patch
└── dist/                 ← gerado pelo build (não versionar)
    └── unpacked/
        ├── main.js
        ├── manifest.json
        └── assets/…
```

> O ponto de entrada **tem que ser `src/main.ts`** — o build do Selene tem isso fixo (`entryPoints: ['./src/main.ts']`).

## `package.json`

Exemplo real (o mod **Jetpack**):

```json
{
  "name": "jetpack",
  "version": "1.0.0",
  "description": "Take your gameplay to new heights",
  "main": "dist/main.js",
  "type": "module",
  "scripts": {
    "start": "project-selene-watch",
    "build": "project-selene-build",
    "watch": "project-selene-watch",
    "copyassets": "project-selene-copy-assets",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "2767mr",
  "license": "MIT",
  "dependencies": {
    "@project-selene/api": "*"
  },
  "devDependencies": {
    "typescript": "~5.5.3"
  },
  "project-selene": {
    "id": "dda5fb84-273c-4351-a20a-3ce2ccb04718",
    "name": "Jetpack"
  }
}
```

Pontos importantes:

- **`"type": "module"`** — obrigatório. Mods são módulos ES.
- **`dependencies."@project-selene/api"`** — a API do Selene. É só isso de dependência obrigatória.
- **`project-selene.id`** — UUID único do mod. Gere com `npx project-selene-set-id` (ele preenche um `crypto.randomUUID()` no `package.json`).
- **`project-selene.name`** — nome exibido. Se ausente, usa o `name` do pacote.
- **`description` / `version`** — vão para o `manifest.json` gerado.

### Scripts disponíveis (binários do `@project-selene/api`)

| Script | Comando | O que faz |
|--------|---------|-----------|
| `build` | `project-selene-build` | Bundla `src/main.ts` → `dist/unpacked/main.js`, copia `assets/`, gera `manifest.json` |
| `watch` / `start` | `project-selene-watch` | Igual ao build, mas em modo *watch* + servidor local para hot reload |
| `copyassets` | `project-selene-copy-assets` | Copia só os assets |
| `set-id` | `project-selene-set-id` | Gera um novo UUID em `project-selene.id` |
| `publish` | `project-selene-publish` | Empacota para distribuição |

## `tsconfig.json`

Exemplo real (do **Keyboard Only**):

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "Preserve",
    "rootDir": "./src",
    "moduleResolution": "Bundler",
    "outDir": "./dist",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true
  }
}
```

Detalhes que importam:

- **`moduleResolution: "Bundler"`** — permite importar com extensão `.js` apontando para arquivos `.ts` (o esbuild resolve).
- **`rootDir: "./src"`** + **`outDir: "./dist"`**.
- **`skipLibCheck: true`** — a tipagem da API do jogo é gigante; isso acelera o type-check.

> Por que os imports usam `.js` (ex.: `from './utils/player.js'`) mesmo o arquivo sendo `.ts`? Porque o output é ESM e o esbuild/TS espera a extensão final do módulo. É a convenção padrão em projetos ESM modernos.

## `manifest.json` (gerado automaticamente)

Você **não escreve** o `manifest.json` à mão — o `project-selene-build` o gera a partir do `package.json` + do que existe em `assets/`. Exemplo gerado (Keyboard Only):

```json
{
  "id": "98089d09-c6b2-496b-848b-38448c4b06ff",
  "name": "Keyboard Only",
  "description": "Comprehensive keyboard-only support…",
  "version": "0.1.0",
  "patches": [
    { "type": "json", "target": "terra/data/database/options.json" },
    { "type": "json", "target": "terra/data/lang/gui.json" }
  ]
}
```

A regra de geração dos `patches` (do `assets.js` do Selene):

- Cada arquivo em `assets/` vira uma entrada de patch.
- Se o nome termina em **`.json-patch`** → `type: "json"`, target = `terra/<caminho sem -patch>`.
- Qualquer outro arquivo → `type: "raw"`, target = `terra/<caminho>`.

Ou seja: a **estrutura de pastas dentro de `assets/` espelha a estrutura de `terra/`**.
`assets/data/database/options.json-patch` → patcheia `terra/data/database/options.json`.

## Build e empacotamento

```bash
npm install          # instala @project-selene/api + typescript
npm run build        # gera dist/unpacked/  (main.js + manifest.json + assets)
```

O `dist/unpacked/` é o conteúdo cru do mod. Para distribuir, ele precisa virar um **`.mod.zip`**:

- O zip deve conter, na raiz: `main.js`, `manifest.json` e a pasta `assets/`.
- ⚠️ **Não use `Compress-Archive` do PowerShell** — ele grava caminhos com `\` dentro do zip e o Selene rejeita. Use `7z`, o `zip` do Unix, ou uma lib Node (`jszip`/`archiver`).

O **Keyboard Only** tem um script próprio (`src/pack.ts`) que usa `jszip` e garante barras `/`:

```ts
import fs from 'fs';
import path from 'path';
import JSZip from 'jszip';

const ROOT = path.resolve(import.meta.dirname, '..');
const SRC  = path.join(ROOT, 'dist/unpacked');
const OUT  = path.join(ROOT, 'dist/keyboard-only.mod.zip');

async function addFolder(zip: JSZip, folder: string, prefix = '') {
  for (const e of await fs.promises.readdir(folder, { withFileTypes: true })) {
    const full = path.join(folder, e.name);
    const zp   = prefix ? `${prefix}/${e.name}` : e.name;
    if (e.isDirectory()) await addFolder(zip, full, zp);
    else zip.file(zp, await fs.promises.readFile(full));
  }
}

const zip = new JSZip();
await addFolder(zip, SRC);
const buf = await zip.generateAsync({ type: 'nodebuffer', compression: 'DEFLATE' });
await fs.promises.writeFile(OUT, buf);
```

Para instalar: copie o `.mod.zip` para `<game>/mods/` e ative no Selene.

➡️ Continue em [04 — API do Selene](04-API-do-Selene).
