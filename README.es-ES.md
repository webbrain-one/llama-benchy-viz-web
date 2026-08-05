

# llama-benchy-viz-web

Panel web para ejecuciones de benchmark de [llama-benchy](https://github.com/eugr/llama-benchy). Consume la secuencia JSONL de `--emit-progress` y envía instantáneas en vivo del ViewModel a través de Server-Sent Events a un panel en el navegador.

Proyecto hermano de la versión de terminal:
[`llama-benchy-viz-tui`](https://github.com/alexziskind1/llama-benchy-viz-tui).
Ambos comparten las mismas capas de dominio y vista: el renderizador web es solo
un adaptador diferente en el límite del ViewModel.

El panel se adapta automáticamente a cuatro modos (iguales que la TUI):

|             | un modelo      | 2-4 modelos      |
|-------------|----------------|------------------|
| **live**    | `live-single`  | `live-race`      |
| **static**  | `static-single`| `static-race`    |

## Esquema

Consume la secuencia JSONL del
[`llama-benchy-progress.v1`](https://github.com/eugr/llama-benchy/blob/main/docs/progress-schema.md)
producida por `llama-benchy --emit-progress`.

## Instalación

La viz web depende de la viz TUI para sus capas `ingest` / `domain` / `view`.
Con `uv` (recomendado), la ruta del proyecto hermano se resuelve mediante
`[tool.uv.sources]`:

```bash
uv venv
uv pip install -e .
source .venv/bin/activate
```

Con `pip` estándar, instala primero el proyecto hermano:

```bash
python -m venv .venv
.venv/bin/pip install -e ../llama-benchy-viz-tui
.venv/bin/pip install -e .
source .venv/bin/activate
```

## Uso

```bash
# Seguir un archivo JSONL que llama-benchy está escribiendo
llama-benchy-viz-web /tmp/progress.jsonl
# abre http://127.0.0.1:8000

# Encadenar directamente desde un benchmark en vivo
llama-benchy --emit-progress - --base-url http://localhost:1234/v1 --model … \
  | llama-benchy-viz-web

# Reproducir un fixture JSONL finalizado con cierre automático
llama-benchy-viz-web --auto-exit /tmp/progress.jsonl

# Forzar un modo específico
llama-benchy-viz-web --mode live-race /tmp/progress.jsonl
```

Abre la URL impresa en un navegador. Varias pestañas pueden conectarse
simultáneamente y recibir la misma transmisión en vivo.

## Opciones

- `[PATH]` — ruta del JSONL o `-` / omitido para entrada estándar (stdin).
- `--host HOST` — dirección de enlace (predeterminado: `127.0.0.1`).
- `--port PORT` — puerto HTTP (predeterminado: `8000`).
- `--mode {static-single,static-race,live-single,live-race}` — anular
  el modo detectado automáticamente.
- `--auto-exit` — salir después de `--hold N` segundos tras `bench_complete`.
- `--hold N` — con `--auto-exit`: segundos para mantener el fotograma final (predeterminado: 10).
- `--name NAME` — etiqueta del encabezado (predeterminado: `benchmark`).
- `--fps HZ` — frecuencia de transmisión del servidor (predeterminado: 8).
- `--show-events` — incluir el panel de eventos dinámico incluso cuando no haya actividad relevante.

## Arquitectura

División en dos capas:

```
Python side (server.py)
   └── ingest → domain → view      (reused from llama-benchy-viz-tui)
        └── ViewModel → JSON       (view_model_json.py)
             └── SSE broadcast     (aiohttp)

Browser side (static/*.js)
   └── EventSource → render()      (vanilla ES modules)
        └── layout + module renderers
             └── uPlot for charts
```

La capa de vista de Python se ejecuta en el servidor; el navegador es un
renderizador puro que consume ModuleSpecs serializados.

## Licencia

MIT — consulte [LICENSE](LICENSE).
