---
title: FASM
description: FPGA Assembly (FASM) Parser and Generator
authors: []
links:
  gh: chipsalliance/fasm
categories:
  - "Tools:Parsers"
tags: []
talk: 142
---

FASM is a plain text format for the configuration of an FPGA. With it, a place and route tool does not need to know the bitstream
format of the device. Removing a line from a FASM file leaves a valid FASM file.

This repository documents the format and has a Python library for reading and writing it, with a parser in pure Python and a faster
one based on ANTLR. FASM was designed by the developers of [F4PGA]({{< ref "/items/f4pga" >}} "F4PGA") and is also used by
[Project X-Ray]({{< ref "/items/prjxray" >}} "Project X-Ray").
