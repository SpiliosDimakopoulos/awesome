---
title: Xeda
description: A cross-platform, cross-EDA, cross-target simulation and synthesis automation platform
links:
  gh: XedaHQ/xeda
  docs: http://xeda.rtfd.io/
categories:
  - "Tools:Managers"
tags: []
talk: 155
---

Xeda runs simulation, synthesis and implementation with open source and commercial EDA tools. A single YAML, TOML or JSON
file describes the design and holds the settings of each flow. Choosing another flow switches the tool.

Among the supported tools are [GHDL]({{< ref "/items/ghdl" >}} "GHDL"), [Yosys]({{< ref "/items/yosys" >}} "Yosys"),
[nextpnr]({{< ref "/items/nextpnr" >}} "nextpnr"), [OpenROAD]({{< ref "/items/openroad" >}} "OpenROAD") and Vivado. Testbenches can
be written with [cocotb]({{< ref "/items/cocotb" >}} "cocotb"). Xeda can also be used as a Python library.
