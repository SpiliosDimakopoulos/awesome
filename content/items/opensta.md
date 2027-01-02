---
title: OpenSTA
description: "A gate level static timing verifier"
links:
  gh: parallaxsw/OpenSTA
categories:
  - "Tools:IC Design"
licenses:
  - "GPL-3.0"
active:
  from: 2018
talk: 195
---

OpenSTA checks the timing of a gate level design. It reads a Verilog netlist, Liberty libraries, SDC constraints, SDF delays and
SPEF parasitics, and is controlled with Tcl commands.

It can run on its own or as the timing engine of another tool, as in [OpenROAD]({{< ref "/items/openroad" >}} "OpenROAD"). Parallax
Software also offers it under a commercial license.
