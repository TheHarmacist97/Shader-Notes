---
type: concept
tags:
  - urp
  - structure
  - unity
  - shaderlab
topics:
  - shader-object
  - shaderlab
  - pipeline-hierarchy
preview: 
---

This section contains information on the fundamentals of working with shaders in Unity URP.

In Unity, when you work with shaders that are part of the graphics pipeline, you usually work with instances of the Shader class. An instance of the `Shader` class is called a Shader object.

A Shader object is a Unity-specific way of working with shader programs; it is a wrapper for shader programs and other information. It lets you define multiple shader programs in the same file, and tell Unity how to use them.

## Inside a Shader object

A Shader object has a nested structure. It organizes information into structures called SubShaders and Passes. It organizes shader programs into **shader variants**.

```mermaid 
flowchart TD

A ===> C(SubShader)

A[Shader Object] -->D(Exposed Properties)

A -.-> L(Hierarchy)

A -.-> M(Fallbacks)

C ==> E(Pass)

C -.-> G("Tags
RenderPipeline = UniversalPipeline")

C -.-> H(LOD)

C -.-> K("Compatible Hardware and
Runtime Settings")

E ==> F(HLSLPROGRAM)

E -.-> I("Tags
LightMode = SRPDefaultUnlit")

class C,E,D internal-link;
```

## Shader Object

Contains the Properties block and the SubShaders block. Also defines the name of the shader in the shader inspector and its position in that hierarchy, and provides shader fallbacks if Unity cannot run the given shader.

## SubShader Block
Contains one or more SubShaders, defines execution orders and Tags for those subshaders. In URP, SubShaders must include the `"RenderPipeline" = "UniversalPipeline"` tag so Unity selects them only when URP is active.

[[SubShader]]

## Passes Block
Contains one or more passes. Each pass contains an `HLSLPROGRAM` block with the actual shader code. URP Passes use `"LightMode"` tags to tell the renderer where in the frame they execute.

[[Pass]]

## Related

See also: [[Structure of a Shader File]] | [[Top Level Declaration]] | [[Exposed Properties]]

See lesson: `p1-unlit` — Your first hand-written URP shader
See lesson: `p7-srp` — Write your own render pipeline in Unity
