# 01 — Visão Geral

## O que é Alabaster Dawn

Alabaster Dawn é um jogo de ação 2D construído sobre uma engine interna chamada **Terra**. Ele **não** roda num navegador comum nem numa engine de jogo tradicional (Unity/Godot/Unreal): ele roda dentro do **NW.js**.

## A stack técnica

```
┌─────────────────────────────────────────────┐
│  NW.js  (Chromium + Node.js no mesmo runtime)│
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │  terra/index.html                      │ │
│  │    └─ carrega terra/dist/bundle.js     │ │
│  │         (engine Terra + jogo,          │ │
│  │          ~12 MB, webpack, NÃO minifi-  │ │
│  │          cado — nomes preservados)     │ │
│  └────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

Pontos importantes dessa stack:

- **NW.js = Chromium + Node.js fundidos.** Isso significa que dentro do jogo você tem **APIs de navegador** (`window`, `document`, `requestAnimationFrame`, `addEventListener`, CSS) **e** APIs de **Node.js** (`require('net')`, `require('fs')`). O mod `Timer` usa exatamente isso para abrir um socket TCP — veja [a página 08](08-Exemplo-Mod-Intermediario).
- **O jogo é um único `bundle.js`** gerado por webpack. Ele **não é minificado**: nomes de classes, funções e variáveis estão preservados. Isso é o que torna o modding viável — dá para ler o código e entender o que cada coisa faz.
- **Os dados ficam em `terra/data/`** como JSON: opções (`database/options.json`), textos/traduções (`lang/gui.json`), inimigos (`enemies/`), mapas (`maps/`), personagens (`chars/`, `players/`, `party/`), etc.

## Estrutura de pastas da raiz do jogo

```
Alabaster Dawn/
├── alabaster_dawn.exe        ← executável (NW.js)
├── terra/                    ← O JOGO
│   ├── index.html            ← ponto de entrada
│   ├── dist/bundle.js        ← engine + jogo (webpack)
│   └── data/                 ← dados em JSON
│       ├── database/options.json
│       ├── lang/gui.json
│       ├── enemies/  maps/  players/  party/  …
├── selene/                   ← O MOD LOADER (Project Selene)
│   ├── index.html  main.js  serviceworker.js  manifest.json
├── mods/                     ← mods empacotados (*.mod.zip)
│   └── keyboard-only.mod.zip
└── dev mods/                 ← projetos de mod em desenvolvimento
    ├── Jetpack/  Timer/  keyboard-only/
```

## Onde o Project Selene entra

Sem o Selene, para modificar o jogo você teria que **editar o `bundle.js` de 12 MB diretamente** — frágil, gigante, e quebra a cada atualização do jogo.

O **Project Selene** é um *mod loader*: ele se coloca entre o NW.js e o jogo, intercepta o carregamento dos arquivos e:

1. Aplica **patches** nos dados (JSON) e, se necessário, no código.
2. Expõe os **internos do jogo** para os mods através de `window.__projectSelene` (sem precisar editar o bundle).
3. Carrega o `main.js` de cada mod como um **módulo ES** e o executa.
4. Fornece uma **camada de injeção** (`Injectable`) que permite sobrescrever métodos de classes do jogo de forma limpa.

O resultado: um mod típico tem **alguns KB** (em vez de 12 MB), **sobrevive a atualizações** do jogo, e pode ser **ligado/desligado** sem reinstalar nada.

➡️ Continue em [02 — Project Selene](02-Project-Selene).
