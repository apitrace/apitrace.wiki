To Do - Miscellaneous
=====================


* Rewrite tracediff in C++:
  * http://code.google.com/p/google-diff-match-patch/
  * http://code.google.com/p/dtl-cpp/
  * http://www.ioplex.com/~miallen/libmba/dl/src/diff.c
  * http://bouillon.math.usu.ru/index.html%3Fp=118.html
  * http://stackoverflow.com/questions/1451694/is-there-a-way-to-diff-files-from-c
  * http://stackoverflow.com/questions/805626/diff-algorithm
  * http://c2.com/cgi/wiki?DiffAlgorithm

* Ability to extract just a single frame from a trace, and all previous calls
  that contributed to it:

  * via a state tracker (i.e., knowledge of how calls affect the state);

    * http://git.cworth.org/git/apitrace/shortlog/refs/heads/apitrace-trim

  * or by leveraging retrace, dumping the calls to emit all state at beginning
    of the frame.


