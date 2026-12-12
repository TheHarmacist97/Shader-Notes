---
type: concept
tags:
  - urp
  - structure
  - unity
  - hlsl
topics:
  - hlsl
  - vertex-data
  - srp-batcher
preview: 
---

Shaders need external data — vertex positions, UVs, normals, textures — to work. The data flow in the graphics pipeline is:

```mermaid
flowchart TD

A(CPU/Engine) -->|Object and Environment Data| B(Vertex Shader)
B --->|"Varyings interpolated per pixel
across the triangle"| C(Fragment Shader)
C -->|Pixel Color|D(Screen)
```

This data is packaged into `structs` so it can be passed from one shader stage to the other.

>[!info] Syntax of struct definition in HLSL
>```cpp
>struct structName
>{
>    type varName : SEMANTIC;
>};
>```
>A semantic is a string that tells the GPU what a field represents. [[Semantics|Learn more about Semantics here]]

## The Two Structs

In URP, the conventional struct names are `Attributes` (vertex input) and `Varyings` (vertex-to-fragment):

```cpp
struct Attributes
{
    float4 positionOS : POSITION;
    float2 uv         : TEXCOORD0;
};

struct Varyings
{
    float4 positionHCS : SV_POSITION;
    float2 uv          : TEXCOORD0;
};
```

`Attributes` = data from the mesh/engine. `Varyings` = data interpolated from vertex stage to fragment stage.

**`Attributes`** vertex shader input:
- `float4 positionOS : POSITION` — vertex position in **Object Space** (`OS` suffix = URP convention)
- `float2 uv : TEXCOORD0` — texture coordinates

**`Varyings`** fragment shader input:
- `float4 positionHCS : SV_POSITION` — position in **Homogeneous Clip Space** (required, written by vertex shader)
- `float2 uv : TEXCOORD0` — UV (passed through or transformed)

>[!note] Struct Customization
>Add any fields you need. Common extras:
>```cpp
>float3 normalOS   : NORMAL;     // in Attributes
>float3 normalWS   : TEXCOORD1;  // in Varyings (transformed to world space)
>float4 color      : COLOR;
>```
> >[!Danger]- Take only what you need
> >Every field in `Varyings` is interpolated across the triangle — pulling unused data wastes bandwidth and interpolator slots.

## Texture and Material Property Declarations

In URP, textures and material scalars are declared separately:

```cpp
// Textures — outside CBUFFER
TEXTURE2D(_MainTex);
SAMPLER(sampler_MainTex);

// Scalars, vectors, colors — inside CBUFFER for SRP Batcher
CBUFFER_START(UnityPerMaterial)
    float4 _MainTex_ST;  // tiling/offset, required for TRANSFORM_TEX
    float4 _Color;
    float  _Gloss;
CBUFFER_END
```

This replaces the old Built-in RP pattern of `sampler2D _MainTex;` and `float4 _MainTex_ST;` at global scope.

## Related

See also: [[Vertex Stage]] | [[Fragment Stage]] | [[Exposed Properties]]

See lesson: `p1-unlit` — Your first hand-written URP shader
