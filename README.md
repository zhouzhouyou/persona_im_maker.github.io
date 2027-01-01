# Persona IM Maker — GitHub Pages

Static production distribution for https://zhouzhouyou.github.io/persona_im_maker.github.io/

Source: [persona_im_maker](https://github.com/zhouzhouyou/persona_im_maker), commit `51a3e69783102aba07d1fb26ba1eed20232dd019`.
Built on January 2, 2027 (Asia/Shanghai) using `:composeApp:composeCompatibilityBrowserDistribution`.

The loader prefers Wasm and falls back to JavaScript when the required Wasm
features are unavailable. Both bundles and their generated resources are included.
The MOV writer loads at startup from `movie-output.js`, with `movie-writer.js` for browsers that need a storage worker.
Pages publishes the repository root from `main`; `.nojekyll` preserves generated
static assets. Replace the previous distribution completely on future updates
to avoid retaining obsolete hashed bundles.
