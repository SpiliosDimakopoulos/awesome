---
title: GDS3D
description: Rendering IC (chip) layouts in 3D
authors: []
links:
  gh:
    - trilomix/GDS3D
    - skuep/GDS3D
  sf: gds3d
categories:
  - "Tools:IC Design"
tags: []
talk: 205
---

GDS3D was developed at the University of Twente. It reads a GDSII file together with a process definition file, which gives the
height and thickness of each layer, and lets you move through the chip in 3D. It can also highlight nets.

Both GitHub repositories are based on the SourceForge project. The one by trilomix adds assemblies of several GDSII files and
export to Gmsh; its last commit is from August 2024. The one by skuep had its last commit in March 2024, and its README describes both
as unmaintained.
