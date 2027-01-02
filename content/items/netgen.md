---
title: Netgen
description: Netlist comparison (LVS) and format manipulation
authors: []
links:
  gh: RTimothyEdwards/netgen
  web: http://opencircuitdesign.com/netgen/
categories:
  - "Tools:IC Design"
tags: []
talk: 217
---

Netgen compares two SPICE or Verilog netlists, usually one extracted from a layout and one from the schematic, and reports where
they differ. This is the layout versus schematic (LVS) check. It takes hierarchy, device classes and device properties into account.

It runs as a Tcl extension, like [Magic]({{< ref "/items/magic" >}} "Magic"), which can extract the layout netlist. It is not related
to the mesh generator of the same name.
