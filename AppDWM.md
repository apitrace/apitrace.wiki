App - Desktop Window Manager (DWM)
==================================

This is only known to work on Windows 7.

* Switch to Windows 7 Basic theme.

* Stop dwm.exe:

    net stop uxsms

* Start dwm.exe

    net start uxsms

* Determine the Dwm.exe process ID via Task Manager

* Inject the DXGI trace DLL into dwm.exe (you need an apitrace build that matches your windows build)

    bin\inject.exe lib\wrappers\dxgitrace.dll dwm-process-id

* Switch to an Aero theme

* Interact with the windows

* When finished switch back to the basic theme and stop uxsms service again.

* The trace should be in C:\Windows\system32\Dwm.trace . See the debug output via DbgView for details.
