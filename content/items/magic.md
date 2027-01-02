---
title: Magic
description: A venerable VLSI layout tool
authors: []
links:
  gh: RTimothyEdwards/magic
  web: http://opencircuitdesign.com/magic/
categories:
  - "Tools:IC Design"
tags: []
talk: 144
---

Magic was written at Berkeley in the 1980s by John Ousterhout, who also created Tcl, and is still developed. It checks the
design rules in the background while you draw.

It reads and writes GDSII. It can also extract the circuit from the layout as a SPICE netlist, with parasitic capacitances for
simulation, or without them for comparing with the schematic in [Netgen]({{< ref "/items/netgen" >}} "Netgen").
