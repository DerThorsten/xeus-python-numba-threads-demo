# xeus-python: numba with threads

A JupyterLite site where numba compiles Python functions to WebAssembly in
the browser and runs them on several cores. The Python kernel (xeus-python)
is built with threads.

Experimental. The packages come from the emscripten-forge channel
`7x-experimental` (emscripten 7), flavor `pthreads`.

- `environment.yml`: the packages of the kernel.
- `content/numba_parallel.ipynb`: numba's own parallel mode: a `prange` loop
  in a function compiled with `parallel=True`, split over numba's threads.
- `content/numba_threads.ipynb`: a function compiled with `nogil=True`, run
  by four ordinary Python threads at the same time.
- `isolate.py`: threads need a cross-origin isolated page; GitHub Pages cannot
  send the headers for that, so a service worker
  ([coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)) adds them.
  JupyterLite's own service worker is switched off in `jupyter-lite.json`.

Build and look at it locally:

    pixi run build
    pixi run serve

Known limits: numba uses at most 4 threads, Chromium-based browsers tested
only. More demos of the threaded kernel:
[xeus-python-threads-demo](https://github.com/DerThorsten/xeus-python-threads-demo).
