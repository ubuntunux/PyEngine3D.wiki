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

- Utility
    - Math
    - Transform
    - Log
    - ...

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