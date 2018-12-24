The flowchart below illustrates how configuration files and manifests are transformed into deliverables which can be used by a build system:

![Build Flowchart](res/flowchart.png)

GlobifestLib/Builders.py is the central hub for doing the work of parsing files and putting together the outputs for the build system to use.  Scripts such as "build" in the top-level of the folder act as a wrapper to extract the information needed and act on it.

This provides these key features:
* The coupling of package definitions with the manifest allows compile-time customization of the packages (source files, definitions, and include paths).
* The generation of header files from the configuration allows the configuration to also be used in source, which can further customize the behavior of the module at compile-time.

Build methods:
* The "build" command generates plain text files with one entry per line, so it can be easily read by a script for inclusion into an external build system.
* The "convert" command generates files which can be used natively by an external build system.
* A tool is provided for plugin to the [waf](https://waf.io/) build system.