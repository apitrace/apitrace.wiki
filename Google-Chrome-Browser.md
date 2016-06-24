Linux
-----

Google Chrome/Chromium does a lot of inter-process comunnication, so it is important to ensure that the renderer process is forked from the right parent and actually gets the LD_PRELOAD environment variable. There are some
chrome options that help with this: `--temp-profile`, `--user-data-dir`, `--single-process`.

This will trace GL:

    apitrace trace \
        --api gl \
      chromium \
        --ignore-gpu-blacklist \
        http://webglsamples.googlecode.com/hg/field/field.html

This will trace EGL:

    apitrace trace \
        --api egl \
      chromium \
        --use-gl=egl \
        --ignore-gpu-blacklist \
        http://webglsamples.googlecode.com/hg/field/field.html

Windows
-------

See https://sites.google.com/a/chromium.org/dev/developers/how-tos/debugging-on-windows/graphics-debugging-in-visual-studio-2013


References
----------

* http://peter.sh/experiments/chromium-command-line-switches/