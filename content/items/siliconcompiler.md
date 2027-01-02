---
title: SiliconCompiler
description: An open source compiler framework that automates translation from source code to silicon
authors: []
links:
  gh: siliconcompiler/siliconcompiler
  web: https://www.siliconcompiler.com/
  docs: https://docs.siliconcompiler.com/
categories:
  - "Tools:Managers"
tags: []
talk: 224
---

SiliconCompiler is a build system for hardware. A build is set up in Python, and the tools can run on the same machine, in
containers, on a cluster or on a remote server.

There are flows for ASICs and FPGAs, and for linting and simulation. They use open source tools such as
[Yosys]({{< ref "/items/yosys" >}} "Yosys"), [OpenROAD]({{< ref "/items/openroad" >}} "OpenROAD"),
[KLayout]({{< ref "/items/klayout" >}} "KLayout") and [nextpnr]({{< ref "/items/nextpnr" >}} "nextpnr"), and some commercial ones.
