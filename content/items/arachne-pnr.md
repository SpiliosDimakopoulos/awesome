---
title: Arachne-pnr
description: Place and route tool for FPGAs (unmaintained)
authors: []
links:
  gh: YosysHQ/arachne-pnr
categories:
  - "Tools:PnRs"
tags: []
talk:
---

Arachne-pnr places and routes designs for the Lattice iCE40 FPGAs. It reads a BLIF netlist, for example from
[Yosys]({{< ref "/items/yosys" >}} "Yosys"), and writes the text format that `icepack` from
[icestorm]({{< ref "/items/icestorm" >}} "icestorm") turns into a bitstream.

It is not maintained anymore. Its README recommends [nextpnr]({{< ref "/items/nextpnr" >}} "nextpnr") as a complete replacement.
