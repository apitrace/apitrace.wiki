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


Currently, d3dretrace will show some warnings when replaying the trace:

    ID3D10Device1::CreateRenderTargetView(this = 0x1ed1de0, pResource = 0x1f8caf0, pDesc = NULL, ppRTView = &0x1f8c580) = S_OK
    warning: failed
    warning: got null for object 0x1f8c580
    ID3D10RenderTargetView::Release(this = 0x1f8c580) = 0
    32366: warning: unknown object 0x1f8c580

These should be benign.

Besides above method desktop windows manager can also be disabled via editing “Desktop Window Manager Session Manager” service in service manager. It can be opened by pressing start + r key then enter "service.msc" without quotes. Detailed instructions on how to do that can be found via googling it or here on help article on [dwm.exe](http://blog.comlog.in/what-is-dwm-exe-why-it-is-running-high-cpu-usage/) process.