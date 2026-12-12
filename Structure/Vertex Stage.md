---
type: concept
tags:
  - urp
  - structure
  - unity
  - hlsl
topics:
  - hlsl
  - vertex-shader
  - coordinate-spaces
preview: 
---

The **Vertex Stage** is the programmable shader stage that handles the processing of individual vertices.

It runs once per vertex on the mesh and applies transformations — most commonly converting vertices from Object (local) space to Clip space in the camera frustum.

## Inputs

The vertex stage receives an `Attributes` struct from the CPU/engine. Declare only the fields you need, tagged with the correct [[Semantics]]:

```cpp
struct Attributes
{
    float4 positionOS : POSITION;   // required
    float3 normalOS   : NORMAL;
    float2 uv         : TEXCOORD0;
    float4 tangentOS  : TANGENT;
    float4 color      : COLOR;
};
```

## Output

The vertex stage returns a `Varyings` struct. The rasterizer interpolates all fields across the triangle and delivers one interpolated `Varyings` per pixel to the fragment stage.

`SV_POSITION` is required on the vertex output.

## Core Transform Functions

These are provided by `Core.hlsl`:

| Function | Input → Output |
|----------|---------------|
| `TransformObjectToHClip(float3 posOS)` | Object → Clip space — the standard first op |
| `TransformObjectToWorld(float3 posOS)` | Object → World space |
| `TransformWorldToHClip(float3 posWS)` | World → Clip space |
| `TransformObjectToWorldNormal(float3 nOS)` | Normal: Object → World space |
| `TransformWorldToViewDir(float3 dirWS)` | World direction → View direction |

### Convenience helpers

```cpp
// Get positions in all spaces at once
VertexPositionInputs posInputs = GetVertexPositionInputs(IN.positionOS.xyz);
OUT.positionHCS = posInputs.positionCS;   // clip space
float3 posWS    = posInputs.positionWS;   // world space (for lighting)

// Get normals and tangents transformed to world space
VertexNormalInputs normInputs = GetVertexNormalInputs(IN.normalOS, IN.tangentOS);
float3 normalWS   = normInputs.normalWS;
float3 tangentWS  = normInputs.tangentWS;
float3 bitangentWS = normInputs.bitangentWS;
```

### UV Tiling and Offset

```cpp
OUT.uv = TRANSFORM_TEX(IN.uv, _MainTex);
// equivalent to: IN.uv * _MainTex_ST.xy + _MainTex_ST.zw
```

## Examples

1. [[UV Visualization]]
2. [[Normal Visualization]]
3. [[Vertex Skewing]]

## Related

See also: [[Fragment Stage]] | [[Shader Data Structs]]

See lesson: `p1-unlit` — Your first hand-written URP shader
See lesson: `p1-wave` — Vertex animation
See lesson: `p3-mvp-u` — Unity's matrices, unwrapped

#VertexShader
