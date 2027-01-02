---
title: RapidWright
description: An open source framework from AMD Research for changing the netlist and implementation of Vivado designs
authors: []
links:
  gh: Xilinx/RapidWright
  web: http://www.rapidwright.io/
categories:
  - "Frameworks"
tags: []
---

RapidWright is a Java framework for working with the netlist and the implementation of designs for AMD FPGAs and adaptive SoCs. It
reads and writes unencrypted Vivado design checkpoint (DCP) files, so a design can be changed outside Vivado and opened there again.

It can also relocate and combine modules that were placed and routed in advance. It can be used from Python too, through the
`rapidwright` package on PyPI. It is not an official AMD product.
