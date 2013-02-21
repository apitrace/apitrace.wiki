App - Unigine Heaven
====================

Using `LD_PRELOAD` with Unigine Heaven results in a [symbol clash](https://github.com/apitrace/apitrace/issues/5#issuecomment-1025742).  The only way to successfully trace Unigine Heaven is to rename `glxtrace.so` as `libGL.so.1` and use `LD_LIBRARY_PATH` as explained in the [README](https://github.com/apitrace/apitrace/blob/master/README.markdown#linux).
