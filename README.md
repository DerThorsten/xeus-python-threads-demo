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
- `content/js_in_threads.ipynb`: JavaScript in Python threads (`pyjs`): each
  thread downloads a file with `await js.fetch(...)` in an event loop of its
  own, and `pyjs.run_sync` in a thread. Waiting for a promise in a thread
  needs JSPI (Chrome, Edge).
- `content/numba_threads.ipynb`: numba compiles a function in the browser;
  with `nogil=True` four Python threads run it at the same time (about 3x
  faster than one). numba's own `parallel=True` is switched off in this build.
- `isolate.py`: threads need a cross-origin isolated page; GitHub Pages cannot
  send the headers for that, so a service worker
  ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)) adds them.
  JupyterLite's own service worker is switched off in `jupyter-lite.json`.

Build and look at it locally:

    pixi run build
    pixi run serve

Known limits: at most 4 threads at the same time (R: 8), a JavaScript object
only works in the thread that made it, Chromium-based browsers tested only.
