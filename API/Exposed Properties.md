---
type: API
tags:
  - urp
  - structure
  - unity
  - shaderlab
topics:
  - shaderlab
  - material-properties
  - srp-batcher
preview: Exposed Properties.png
---
Exposed Properties are variables declared in the `Properties{...}` block that are open to editing via the Inspector or scripts.

```cpp
Properties
{
    _MainTex ("Texture", 2D) = "white" {}
    _AmbientLight("Ambient Light", Color) = (0,0,0,0)
    [Range(0, 10)] _Gloss("Glossiness", Float) = 1
    _Color("Albedo", Color) = (1,1,1,1)
    _SpecSteps("Specular Posterize Steps", Int) = 3
    _DiffSteps("Diffuse Posterize Steps", Int) = 8
}
```

The Inspector renders the above as: ![[Exposed Properties.png]]

>[!info]- Exposed Property Syntax
>Any exposed property follows this syntax:
>`[optional: attribute] _Name("Display Text In Inspector", type name) = default value`
>Check out the various types and modifiers in ShaderLab [here](https://docs.unity3d.com/Manual/SL-Properties.html)

## URP: CBUFFER Requirement

In URP, all non-texture material properties must be declared inside a `CBUFFER_START(UnityPerMaterial)` block inside the HLSL code. This is required for **SRP Batcher** compatibility.

```cpp
// Textures and samplers — declared OUTSIDE the CBUFFER
TEXTURE2D(_MainTex);
SAMPLER(sampler_MainTex);

// All other properties — INSIDE the CBUFFER
CBUFFER_START(UnityPerMaterial)
    float4 _MainTex_ST;   // tiling/offset is always needed even for textures
    float4 _Color;
    float4 _AmbientLight;
    float  _Gloss;
    int    _SpecSteps;
    int    _DiffSteps;
CBUFFER_END
```

>[!warning] SRP Batcher Break
>If any property is declared outside the CBUFFER (as a global), the SRP Batcher will **silently fall back** to per-object draw calls. Unity will show a warning in the shader inspector.

See also: [[Material API]] for how to update these from C# scripts.

## Related

See also: [[Shader Data Structs]] | [[Structure of a Shader File]]

See lesson: `p1-tex` — Properties, textures and time

> [!warning] Review
> - `[Range(0, 10)] _Gloss("Glossiness", Float)`: `Range` is a property *type*, not an attribute — `_Gloss("Glossiness", Range(0, 10)) = 1`.
> - `Int` is a legacy float-backed type; Unity recommends `Integer` (2021.1+) when the HLSL side is declared `int`.
