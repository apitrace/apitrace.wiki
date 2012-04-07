To Do - Tracing
===============


* Make [EXT_texture_from_pixmap](http://www.opengl.org/registry/specs/EXT/texture_from_pixmap.txt) traces replayable, by emiting a fake glTexImage2D calls on glXBindTexImageEXT calls

* Consider using LZ4:
  * http://code.google.com/p/lz4/

* Consider switching to standard Snappy framing format:
  * http://code.google.com/p/snappy/issues/detail?id=34
  * http://code.google.com/p/snappy/source/browse/trunk/framing_format.txt

* Better multi-arch support on Windows/Linux -- allow one set of binaries to
  trace both 32/64 bits applications.

* Trace via DLL injection on Window:
  * https://github.com/apitrace/inject

* Allow clamping to a GL version or a number of extensions.
  * https://github.com/apitrace/apitrace/tree/clamp

* Put (de)compression in a separate thread
  * https://github.com/apitrace/apitrace/tree/threaded-trace

* Trace TSCs
  * https://github.com/apitrace/apitrace/tree/timing-trace

* Trace window sizes somehow
  * https://github.com/apitrace/apitrace/issues/59

* Allow to distinguish between the calls really done by the program, vs the
  fakes one necessary to retrace correctly.

* Start tracing on demand (e.g., key-press, or by frame no), emitting calls
  that recreate all current state.
  * https://github.com/apitrace/apitrace/issues/31

* Add option to include call stack frames in the trace.
  * http://stackoverflow.com/questions/77005/how-to-generate-a-stacktrace-when-my-gcc-c-app-crashes

* Trace the internal GL calls done by GLU on Mac OS X & Windows.

