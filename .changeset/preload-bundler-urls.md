---
"@card3d/core": patch
---

`preload()` now asks for the files a bundler actually emits. Its table of parts held plain file names, resolved at run time with `new URL(name, import.meta.url)`, which Vite, Rollup and webpack leave alone, so in a bundled app every preload went to an unhashed `/assets/chunk_N.….wasm` that didn't exist (HTTP 404) and the parts were downloaded a second time when they loaded. The table now holds literal `new URL("./file", import.meta.url)` entries, which bundlers rewrite (or inline) like the loads themselves.
