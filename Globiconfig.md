# Usage
From the top-level directory, run `config` to open the GUI.

You can open a specific file from the command line with:

    config <path-to-project-file>

Example in bash:

    ./config ./samples/HelloWorld/HelloWorld.gproj

# Main Window

![Main GUI](res/config-main.png)

## Config Tree

All of the configurations in the project are displayed in the tree on the left.  Select an item to see more information about it appear on the right.

The tree hierarchy is determined by the config definitions.

## Current View

The current view affects what values you see in the value field and--perhaps most importantly--**where your changes are saved to**.

In the layer drop-down, you can see the currently shown variant for each layer defined in the project:

![Layers](res/config-view.png)

# Description

The description box shows any explanatory information about the selected parameter (if provided by the config definition).  This text can be copied to the clipboard, but not changed within the GUI.

The purpose of this field is to provide related information or instructions to project engineers to determine how to select a value for the given parameter.

# Source

This shows additional the sources of displayed information about the parameter *in the current view*:

* The definition file in which the parameter was found.
* A list of all the various configuration settings at each layer/variant of the view, or an indication that no layer/variant defines this value in the current view.
* The effective setting (considering layer overrides) is denoted with an asterisk `*`.

![Source](res/config-source.png)