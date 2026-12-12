---
type: concept
tags:
  - urp
  - structure
  - unity
  - hlsl
topics:
  - hlsl
  - semantics
preview: 
---

A **semantic** is a string attached to a shader input or output that conveys the intended use of that parameter to the GPU. They are required on all variables passed between shader stages.

```cpp
struct MyStruct
{
    type varName : SEMANTIC;
};
```

## Input Semantics (Vertex Stage / Attributes)

| Semantic | Typical Type | Data |
|----------|-------------|------|
| `POSITION` | `float4` | Vertex position in object space |
| `NORMAL` | `float3` | Surface normal |
| `TANGENT` | `float4` | Tangent vector (used for normal mapping) |
| `TEXCOORD0` | `float2`..`float4` | First UV channel |
| `TEXCOORD1`..`TEXCOORD7` | `float2`..`float4` | Additional UV channels |
| `COLOR` | `float4` | Per-vertex color |
| `SV_VertexID` | `uint` | Index of the current vertex |

## System-Value Semantics

| Semantic | Stage | Meaning |
|----------|-------|---------|
| `SV_POSITION` | Vertex out / Fragment in | Clip-space position (required on vertex output) |
| `SV_Target` | Fragment out | Final pixel color written to the render target |
| `SV_Depth` | Fragment out | Override the depth buffer value for this pixel |

## Interpolation Slots (Varyings)

Any `TEXCOORD` slot in the `Varyings` struct can carry arbitrary data — not just UVs. The rasterizer linearly interpolates every field across the triangle before passing them to the fragment shader.

```cpp
struct Varyings
{
    float4 positionHCS : SV_POSITION;  // clip-space position — required
    float2 uv          : TEXCOORD0;    // can be any float2, not just UVs
    float3 normalWS    : TEXCOORD1;    // world-space normal passed through
    float4 col         : COLOR;        // per-vertex color
};
```

## URP Field Naming Convention

URP uses a consistent suffix convention for field names in structs. These are **not** HLSL semantics — just naming conventions used in URP's own ShaderLibrary code:

| Suffix | Space |
|--------|-------|
| `OS` | Object Space |
| `WS` | World Space |
| `VS` | View Space |
| `HCS` | Homogeneous Clip Space |
| `SS` | Screen Space |

```cpp
float3 positionOS;   // object space
float3 positionWS;   // world space
float4 positionHCS;  // clip space (used in Varyings with SV_POSITION)
float3 normalOS;     // object space normal
float3 normalWS;     // world space normal
```

See also: [[Shader Data Structs]]

## Related

See also: [[Vertex Stage]] | [[Fragment Stage]]

See lesson: `p1-unlit` — Your first hand-written URP shader

> [!warning] Review
> - `SV_VertexID` is a system-value semantic, so it fits the second table; it's read as `uint vertexID : SV_VertexID` in `Attributes` or as a vertex-function parameter.
