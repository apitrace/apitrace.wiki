App - Steam Games
=================


Linux
-----

* Build a 32bit version of apitrace as described in the [build instructions](https://github.com/apitrace/apitrace/blob/master/INSTALL.markdown#linux--mac-os-x)

* Disable the overlay by unticking _Settings_ > _In-Game Settings_ > _Enable Steam Community In-Game_.

* Ensure you have no instance of steam client running.

* Invoke the Steam client as 

        DEBUGGER="apitrace trace" steam steam://rungameid/12345

  where 12345 should be replaced with the appropriate steam app id for the game.

  On 64-bits distributions there might be a few messages like

        ERROR: ld.so: object '.../glxtrace.so' from LD_PRELOAD cannot be preloaded: ignored.

  because `ld.so` fails to preload the 32-bits `glxtrace.so` into 64-bits
  `sh`/`bash` processes, but these messages are harmless and can be ignored.

<!--
Steam client also uses a LD_PRELOAD shared object to overlay information on top
of the games.  With top of master, apitrace should not crash with the overlay,
but it won't capture it properly neither.  To avoid the overlay altogother
disable "Settings" > "In-Game Settings" > "Enable Steam Community In-Game".  To
capture the overlay rendering you must use the alternative injection mechanism
of using LD_LIBRARY_PATH, as described on the [README](https://github.com/apitrace/apitrace/blob/master/README.markdown#linux).
-->

