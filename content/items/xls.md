---
title: XLS
description: Accelerated HW Synthesis
authors: []
links:
  web: http://google.github.io/xls/
  gh: google/xls
categories:
  - "Tools:Synthesizers"
tags: []
talk: 199
---

XLS is a high level synthesis toolchain that generates Verilog and SystemVerilog. Designs are written in DSLX, a language inspired
by Rust, or in C++ through the experimental XLS[cc] frontend.

The same design can run as native code on the host, for simulation or for use in software, and there are tools to help verify
formally that this code and the generated hardware are functionally identical. The project calls itself experimental, and DSLX can
change in incompatible ways.
