---
title: OpenROAD
description: Physical design application for digital integrated circuits
authors: []
links:
  web: https://theopenroadproject.org/
  gh: The-OpenROAD-Project/OpenROAD
categories:
  - "Tools:IC Design"
tags: []
talk: 115
---

OpenROAD covers the physical design of digital chips: floorplanning, placement, clock tree synthesis, routing and finishing. It
can be scripted in Tcl and Python, and uses [OpenSTA]({{< ref "/items/opensta" >}} "OpenSTA") for timing analysis.

[OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) is the project's own flow from RTL to GDSII.
It adds [Yosys]({{< ref "/items/yosys" >}} "Yosys") for synthesis and [KLayout]({{< ref "/items/klayout" >}} "KLayout") for writing
the GDSII file and for the DRC and LVS checks.
