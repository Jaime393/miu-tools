# HERRAMIENTAS — Jaime393/miu-tools

Fuente: `~/workspace/mineria/miu-tools/MINERIA.md` Parte 1 §1.4 (solo SÉ). Los dos módulos que nombra el README existen y son código real.

## `df_calculator_advanced.js` (1.182 bytes, 1 línea)

Define 4 funciones y las exporta (`module.exports={hill,zipf,ks,xmin}`):

- `hill` — Hill-MLE. Devuelve alpha, df = alpha − 1, se, n, xmin.
- `zipf` — Zipf-OLS. Devuelve df = |pendiente|, r2, n.
- `ks` — Prueba KS. Devuelve D, pValue, ok = pValue > 0.1.
- `xmin` — Busca el mejor xmin entre los valores únicos, con alpha entre 1,5 y 5.

## `cohere_search.py` (878 bytes, 16 líneas)

- `rerank(q, docs, n=5)` — Llama a `https://api.cohere.com/v2/rerank` con modelo `rerank-v3.5` y la clave leída de la variable de entorno `COHERE_API_KEY` (nombre de variable; el archivo no trae valor).
- `search(q, k=5)` — Hace POST a la URL leída de la variable de entorno `MIU_SEARCH_WEBHOOK` (nombre de variable; el archivo no trae valor) y falla con `ValueError("MIU_SEARCH_WEBHOOK not set")` si no está definida.
- Como programa principal, busca la consulta de los argumentos (o `"fractal dimension"` por defecto) e imprime el resultado como JSON.

## Lo que dice el README

`README.md` (207 bytes, 10 líneas) dice: "# miu-tools", "Herramientas del ecosistema MIU.", y bajo "## Módulos" lista `df_calculator_advanced.js: D_f Hill+Zipf+KS` y `cohere_search.py: Búsqueda semántica Cohere rerank-v3.5`, y el DOI `https://doi.org/10.5281/zenodo.20547558`.
