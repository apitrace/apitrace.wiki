Linux
-----

Google Chrome/Chromium does a lot of inter-process communication, and by default the calls to GL are done in a "GPU process".  The easiest way to make sure apitrace is able to intercept the calls is to use the `--single-process` flag.

This will trace GL:

    apitrace trace \
        --api gl \
      chromium \
        --ignore-gpu-blacklist \
        --single-process
        http://webglsamples.googlecode.com/hg/field/field.html

This will trace EGL:

    apitrace trace \
        --api egl \
      chromium \
        --use-gl=egl \
        --ignore-gpu-blacklist \
        --single-process
        http://webglsamples.googlecode.com/hg/field/field.html

Other useful options are `--temp-profile` and `--user-data-dir`.


Windows
-------

See https://sites.google.com/a/chromium.org/dev/developers/how-tos/debugging-on-windows/graphics-debugging-in-visual-studio-2013


References
----------

* http://peter.sh/experiments/chromium-command-line-switches/
