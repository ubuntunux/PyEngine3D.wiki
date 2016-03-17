Welcome to the GuineaPig wiki!

### What is GuineaPig
* Opensource 3D engine write in python

## Dependency modules.
 - python 3.5.1
 - Anaconda3-2.4.1 ( https://www.continuum.io/downloads )
 - accelerate 2.0 ( anaconda accelerate library )
 - numpy 1.10.4
 - numba 0.23.1
 - PIL 1.1.7 (pillow)
 - pyqt4
 - pyopengl 3.1
 - pyopengl_accelerate 3.1
 - pyopencl 2015.2
 - pycuda 2015.1
 - pyautogui 0.9.31
 - python3-xlib-0.15.tar.gz ( install 하기전에 2to3 변환 필요 )

### Current Issue
----
 - Split OpenGLWindow and QTWidget
 - Using glutinit

----
### TODO
#### UI
- [ ] object list
- [v] add primitive button
- [ ] delete primitive button
- [ ] transform gizmo
- [ ] load obj file
- [ ] draw mode change
- [ ] solidd, wire
- [ ] object info window
  - translate, rotation, scale
  - matrix
  - quaternion

#### Object Module
 - [ ] import obj
 
#### Primirive Module
 - [ ] Triangle, Quad, TriangleFan, Cube, Sphere, Cylinder

#### Rendering
 - [ ] default shader
 
#### Change Draw Mode
 - [ ] wire, solid, unlit, shading, texture

#### System
 - [ ] main loop
 - [ ] save environment
 - [ ] load environment