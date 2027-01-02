---
title: Highly Agile Masks Made Effortlessly from RTL (HAMMER)
description: A physical design framework that wraps around vendor specific technologies and tools to provide a single API to create ASICs
authors: []
links:
  gh: ucb-bar/hammer
  docs: https://hammer-vlsi.readthedocs.io
  web: https://fires.im/micro19-slides-pdf/04_hammer_vlsi.pdf
categories:
  - "Tools:IC Design"
  - "Tools:Managers"
tags: []
talk: 218
---

Hammer generates the scripts for the physical design tools of an ASIC flow and passes the output of one step, such as synthesis,
to the next one. What is specific to a tool or a technology is in plugins, so the rest of the flow can be reused in another project.

The repository has technology plugins for ASAP7, Sky130 and Nangate45. Hammer is part of
[Chipyard](https://github.com/ucb-bar/chipyard), which documents
[example flows](https://chipyard.readthedocs.io/en/latest/VLSI) for ASAP7 and Sky130.
