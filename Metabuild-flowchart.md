The flowchart below illustrates how configuration files and manifests are transformed into deliverables which can be used by a build system:

![Build Flowchart](res/flowchart.png)

The output of the manifest parser are plain text files with one entry per line, so it can be easily read by a script for inclusion into the build system.

This provides these key features:
* The coupling of module configuration with the manifest allows compile-time customization of the sources, definitions, and include paths used.
* The generation of header files from the configuration allows the configuration to also be used in source, which can further customize compile-time or run-time behavior of the module.