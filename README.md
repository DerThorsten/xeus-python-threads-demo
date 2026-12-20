# xeus-python with threads

A JupyterLite site whose Python kernel (xeus-python) is built with threads:
`threading`, thread pools and threaded numpy run in the browser.

Experimental. The packages come from the emscripten-forge channel
`7x-experimental` (emscripten 7), flavor `pthreads`.

- `environment.yml`: the packages of the kernel.
- `content/threads.ipynb`: the demo notebook.
- `content/scipy_threads.ipynb`: scipy with `workers=4` (nearest neighbours,
  Fourier transforms).
- `content/r_threads.ipynb`: the R kernel (xeus-r) with threads: a vine
  copula fit with `rvinecopulib`, on one core and on four.
- `isolate.py`: threads need a cross-origin isolated page; GitHub Pages cannot
  send the headers for that, so a service worker
  ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)) adds them.
  JupyterLite's own service worker is switched off in `jupyter-lite.json`.

Build and look at it locally:

    pixi run build
    pixi run serve

Known limits: at most 4 threads at the same time (R: 8), no JavaScript calls from
threads, Chromium-based browsers tested only.
