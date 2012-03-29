To Do - Retracing
=================

* Support more EGL platforms:
  * https://github.com/hantempo/apitrace/commit/1ac4a5b8b11e026cadeefc50996904cfcba45b94
  * http://www.g-truc.net/post-0457.html

* Support [DDS file format](http://code.google.com/p/nvidia-texture-tools/wiki/DdsFileFormat) instead of PNG to preserve HDR content.

* Use visuals that best match those used in the trace; specially auto
  detect single/double buffer visuals.

* Respect multiple context sharing of the traces.

* Support multiple threads

* Leverage `ARB_debug_output` where available.

* D3D support.
  * https://github.com/apitrace/apitrace/tree/d3dretrace
