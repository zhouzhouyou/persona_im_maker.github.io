# Persona IM Maker — GitHub Pages

Static production distribution for https://zhouzhouyou.github.io/persona_im_maker.github.io/

Source: [persona_im_maker](https://github.com/zhouzhouyou/persona_im_maker), commit `5b1cc64d9848862b019b4048db4a4ef42dae2e8e`.
Built on January 3, 2027 (Asia/Shanghai) using `:composeApp:composeCompatibilityBrowserDistribution`.

The loader prefers Wasm and falls back to JavaScript when the required Wasm
features are unavailable. Both bundles and their generated resources are included.
The MOV writer loads at startup from `movie-output.js`, with `movie-writer.js` for browsers that need a storage worker.
Pages publishes the repository root from `main`; `.nojekyll` preserves generated
static assets. Replace the previous distribution completely on future updates
to avoid retaining obsolete hashed bundles.
