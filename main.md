![PyEngine3D](https://github.com/ubuntunux/PyEngine3D/blob/master/PyEngine3D.png)

## What is PyEngine3D?
Opensource Opengl 3D engine was written in python.

## Structure
- Core Manager
    - manage other managers
    - keyboard/mouse input
    - communication with GUI tool

- Resource Manager
    - Load/Save resources ( texture, shader, mesh, material, ... )

- Renderer
    - Control render pipeline

- Scene Manager
    - Create scene objects in runtime. ( camera, light, staticmesh, ...)
    - Scene shader constants

- Utility
    - Math
    - Transform
    - Log
    - ...

- Primitive
    - Basic primitive ( quad, triangle, ... )
    - Mesh
    - Mesh shader constants

- Object
    - Camera
        - Transform Object
    - Light
        - Transform Object
    - StaticMesh
        - Mesh
        - Material Instance
        - Transform Object

- Material System
    - Material Instance (.matinst)
        - Material Template (.mat)
        - Fragment Shader (.frag)
        - Vertex Shader (.vert)
    - Final Shader Code = Shader + Material Template
    - Runtime uniform data binding : Final Shader Code + Material Instance