# Linux Host #

To trace the host OpenGL calls there is nothing special required besides using 32-bits Linux binaries of apitrace for tracing 32-bits Windows applications.

# Windows Native #

## Pure Wine
It's possible to use the Windows 32-bits binaries of apitrace inside WINE to capture the D3D9 calls done by the Windows application.
 
However a straightforward invocation of `apitrace trace` will _not_ work.

    $ export WINEDEBUG=+debugstr
    $ wine ~/projects/apitrace/build/mingw32/apitrace.exe trace -a d3d9 -v tri.exe
    info: found Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll
    inject Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll tri.exe
    warning: Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll was never used: application probably does not use this API

It's necessary to to tell WINE to load the wrapper `d3d9.dll` natively, instead of replacing it with WINE's built-in implementation via the `WINEDLLOVERRIDES` environment variable

    $ export WINEDEBUG=+debugstr
    $ export WINEDLLOVERRIDES='Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll=n'
    $ wine ~/projects/apitrace/build/mingw32/apitrace.exe trace -a d3d9 -v tri.exe
    info: found Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll
    inject Z:\home\jfonseca\projects\apitrace\build\mingw32\wrappers\d3d9.dll tri.exe
    apitrace: loaded into Z:\home\jfonseca\projects\apitrace\tests\build\mingw32\apps\d3d9\tri.exe
    apitrace: tracing to Z:\home\jfonseca\projects\apitrace\tests\build\mingw32\apps\d3d9\tri.trace

And it is of course possible to replay the trace inside WINE too:

    $ wine ~/projects/apitrace/build/mingw32/d3dretrace.exe tri.trace 
    Rendered 1 frames in 0.336947 secs, average of 2.96783 fps

## [Bottles](https://usebottles.com/)


Open the Bottle, go to **Preferences**, section **System**.

- in **DLL Overrides** enter the location of the apitrace dll.
- in **Environment Variables** enter `WINEDEBUG`

![Screenshot from 2022-07-13 15-02-38](https://user-images.githubusercontent.com/2457435/178740052-fed3bba2-6b8f-440a-9508-9900cda62590.png)
![Screenshot from 2022-07-13 15-00-40](https://user-images.githubusercontent.com/2457435/178739790-be9a1bcc-c0eb-4263-a2ed-361db5d66c79.png)



#### Running the application

Inside the Bottle, you can create a `.bat` file containing:
```
C:\apitrace-11.1-win32\bin\apitrace trace -a d3d9 -v your_application.exe
```

Your `your_application.trace` file can be found on your Desktop (`users/yourUserName/Desktop`) inside the bottle.