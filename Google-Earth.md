
Windows
-------

Doing `apitrace trace googleearth` works.

However dropping the opengl32.dll on the `Google Earth\client` directory no
longer works on recent versions of Google Earth in OpenGL mode.  Instead it's
necessary to put the opengl32.dll in the `Google Earth\client\alchemy\ogl`.
