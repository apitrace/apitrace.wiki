To Do - Miscellaneous
=====================


* Side-by-side trace diffing; either as a separate tool on or the GUI.
  * https://github.com/apitrace/apitrace/blob/master/scripts/tracediff.py

* Ability to extract just a single frame from a trace, and all previous calls
  that contributed to it:

  * via a state tracker (i.e., knowledge of how calls affect the state);

    * http://git.cworth.org/git/apitrace/shortlog/refs/heads/apitrace-trim

  * or by leveragine retrace, dumping the calls to emit all state at beginning
    of the frame.


