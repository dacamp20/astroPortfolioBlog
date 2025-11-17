---
title: "3D Renderer — Per-Pixel Phong Shading Graphics Engine"
description: "A custom 3D rendering pipeline built from scratch, including rasterization, shading, camera transforms, and mesh loading."
pubDate: 2024-07-15
heroImage: '/src/assets/blog-placeholder-3.jpg'

tags: ["C++", "Graphics", "OpenGL", "Shaders", "Computer Graphics"]
---

## Overview
This project is a small but complete **3D graphics renderer** built using C++ and GLSL shaders.  
It supports mesh loading, per-pixel Phong lighting, camera controls, and rasterization.

This project helped strengthen my understanding of **how real graphics engines work under the hood**.

---

## Features
- Custom vertex + fragment shaders  
- Per-pixel Phong shading  
- Camera transform matrix  
- Mesh loading  
- Triangle rasterization  
- Lambert, Gouraud, and Phong comparisons  
- Adjustable lighting & materials  

---

## Key Technical Concepts
- Model, View, Projection matrices  
- Vertex interpolation  
- Depth buffering  
- Normals + specular highlights  
- Shader uniform handling  
- Coordinate system transformations  

---

## Challenges
Correcting the normal interpolation across triangles took the longest time.  
I also had to debug incorrect camera transform behavior until I fully understood homogeneous coordinates.

---

## Notes
This project directly improved my understanding of course topics in computer graphics and linear algebra.

