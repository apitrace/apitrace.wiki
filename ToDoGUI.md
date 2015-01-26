To Do - GUI
===========

* See also https://github.com/apitrace/apitrace/labels/GUI

* Visualize meshes in draw commands.
  * https://github.com/apitrace/apitrace/issues/2

* Breakpointing and step-by-step debugging, by making glretrace work like a daemon.
  * See also https://github.com/apitrace/apitrace/issues/51

* Trace statistics view for things like:
  * graphs of per frame:
    * primitives/draw calls counts (all different draw call types in frame added together)
    * state changes
    * shader changes (with indications for frames that also create shaders)
    * resource copies & creations
    * texture upload amounts
    * etc
  * whole trace overall statistics for:
    * max & avg values for graphed items
    * avg per frame call counts for every GL/ES call
  * Alternatively this could be just output from "apitrace stats" with ASCII graphs...
