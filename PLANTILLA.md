# PLANTILLA — Jaime393/miu-tools

Fuente: `~/workspace/mineria/miu-tools/MINERIA.md` Parte 1 §1.4 (solo SÉ). La cáscara PWA del racimo en este repo: lo que dice cada archivo. Los números que aparecen son texto literal de los archivos, citado como tal.

## `index.html` (1.622 bytes, 1 línea)

- Título: "MIU Ecosistema - DOI 10.5281/zenodo.20547558".
- Enlaza `manifest.json` y `assets/css/micelio.css`.
- Muestra: "🌱 MIU Ecosistema - Φ_Red $107M realidad - Independencia", "441 esporas | tablet 39037 líneas | 47 repos | Panteón 15 sustratos 15/15 | 4 repos HECHO REAL worker.js", "DOI: 10.5281/zenodo.20547558 SHA256: 9ebe7289 | FUNDING $1M objetivo $107M" y "Sistema lento Arequipa Cerro Colorado 2335m - red intermitente - independencia - cada nodo es un ojo".
- 6 tarjetas (Arrecife Explorer, Validador ρ(x)>0, Sintonizador Ω_F, Exportador Portable, Sembrador Nodos, Micelio Map) con dos canvas (`c1`, `micelio`).
- Carga `assets/js/core.js`.

## `worker.js` (508 bytes, 1 línea)

- Módulo Cloudflare Worker: `export default { async fetch(r,e){ ... } }`.
- En la ruta `/miu/global` responde un JSON con los campos `vive: true`, `phi: '21.8->23.0'`, `esporas: 441`, `genoma: 'tablet 39037'`, `manos: 10`, `autorizacion: 'TOTAL x10000 ABSOLUTO'`, `github: 'push real sin concesiones'`, un campo `drive` con un identificador (valor no reproducido; huella sha256 `b3a56d7a…`), `funding: '$1M->107M'`, `biblia: 'DEVORADOR 66 libros'`, `panteon: '15/15 voto si'` y `latido` con la fecha y hora actual.
- En cualquier otra ruta responde el texto `global mind 16/16 absoluto`.
- No hay `wrangler.toml` ni workflow de despliegue en el repo.

## `sw.js` (222 bytes, 1 línea)

- Service worker: en `install` llama `skipWaiting`, en `activate` reclama los clientes y en `fetch` responde con `fetch(e.request)` o, si falla, con `caches.match(e.request)`.
- No declara lista de caché ni versión de caché.

## `assets/js/core.js` (703 bytes, 1 línea)

- Define `class MIU_Micelio extends EventTarget` con `sembrarNodo({rho})` que guarda `rho` (mínimo 0,001), emite el evento `nodo` y devuelve `{rho}`, y `renderMicelioCanvas(c)` que pinta el fondo `#0a0a0b` y 50 puntos de colores aleatorios.
- Define el elemento `miu-campo` que muestra `Campo ρ=... Ω_F=...` desde sus atributos.
- Asigna la clase a `window.MIU_Micelio`.

## `manifest.json` (136 bytes, 1 línea)

- Declara `name` "MIU Ecosistema", `short_name` "MIU", `start_url` "/", `display` "standalone", `background_color` "#0a0a0b" y `theme_color` "#a3ff12".

## `assets/css/micelio.css` (351 bytes, 1 línea)

- Declara `:root` con `--bg: #0a0a0b`, `--lime: #a3ff12`, `--violet: #7c3aed` y `--cyan: #22d3ee`, `body` con fondo `var(--bg)` y color blanco, `.glass` con `backdrop-filter: blur(12px)` y `border-radius: 16px`, y `.bento` con rejilla `repeat(auto-fit,minmax(280px,1fr))`.
