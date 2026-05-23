# Wiki — Modding de Alabaster Dawn com Project Selene

Documentação completa, em português, sobre como o jogo **Alabaster Dawn** funciona, o que é o mod loader **Project Selene**, suas bibliotecas, e como criar mods — do mais simples ao mais complexo.

> Esta Wiki foi escrita a partir da leitura do código real do jogo (`terra/dist/bundle.js`), da API do Selene (`@project-selene/api`) e de três mods reais (`Jetpack`, `Timer`, `Keyboard Only`).

---

## Índice

| # | Página | Conteúdo |
|---|--------|----------|
| 01 | [Visão Geral](01-Visao-Geral) | O que é o jogo, a stack técnica (NW.js), e onde o Selene entra |
| 02 | [Project Selene](02-Project-Selene) | O mod loader: o que é, como funciona, como ativa/desativa mods |
| 03 | [Estrutura de um Mod](03-Estrutura-de-um-Mod) | `package.json`, config `project-selene`, pastas, build, `manifest.json`, distribuição |
| 04 | [API do Selene](04-API-do-Selene) | `@project-selene/api`: `terra`, `Injectable`, `Mod`, hooks, hot reload |
| 05 | [Internos do Jogo](05-Internos-do-Jogo) | Globais (`g_player`, `g_scene`, `g_options`…), classes-chave, enums, pipeline de input |
| 06 | [JSON Patches](06-JSON-Patches) | Patches `raw` e `json`, RFC 6902, modificar `options.json` e `gui.json` |
| 07 | [Exemplo: Mod Simples](07-Exemplo-Mod-Simples) | **Jetpack** — passo a passo, do zero |
| 08 | [Exemplo: Mod Intermediário](08-Exemplo-Mod-Intermediario) | **Timer** — múltiplos injects + módulos Node |
| 09 | [Exemplo: Mod Complexo](09-Exemplo-Mod-Complexo) | **Keyboard Only** — arquitetura em features, hooks, opções |
| 10 | [Receitas](10-Receitas) | Trechos prontos para tarefas comuns |
| 11 | [Solução de Problemas](11-Solucao-de-Problemas) | Armadilhas e lições aprendidas |

---

## Por onde começar

- **Nunca fez um mod?** Leia 01 → 02 → 03 → 04 → 07.
- **Já entende o básico e quer construir algo?** Vá direto para 05 (internos) + 10 (receitas).
- **Quer modificar dados do jogo (opções, textos, inimigos)?** Veja 06.
- **Algo quebrou?** 11.

## Convenções

- Caminhos relativos à raiz do jogo: `d:\Jogos\steam\steamapps\common\Alabaster Dawn\`.
- Código de exemplo é TypeScript (a linguagem padrão dos mods Selene).
- `terra/` = a pasta do jogo em si (engine "Terra" + dados). `selene/` = o loader. `mods/` = mods empacotados. `dev mods/` = projetos de mod em desenvolvimento.
