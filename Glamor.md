Per https://lists.freedesktop.org/archives/mesa-dev/2017-February/145665.html
  
    export MESA_EXTENSION_OVERRIDE="-GL_ARB_buffer_storage"
    apitrace trace /usr/bin/Xephyr -glamor :1 -screen 1024x768
