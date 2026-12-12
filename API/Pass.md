---
type: concept
tags:
  - urp
  - structure
  - unity
  - shaderlab
  - hlsl
topics:
  - shaderlab
  - hlslprogram
  - lightmode
preview: 
---

A URP Pass block inside a [[SubShader]] looks like this:

```cpp
Pass
{
    Tags { "LightMode" = "SRPDefaultUnlit" }

    HLSLPROGRAM
    #pragma vertex vert
    #pragma fragment frag

    #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"

    TEXTURE2D(_MainTex);
    SAMPLER(sampler_MainTex);

    CBUFFER_START(UnityPerMaterial)
        float4 _MainTex_ST;
    CBUFFER_END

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

    Varyings vert(Attributes IN)
    {
        Varyings OUT;
        OUT.positionHCS = TransformObjectToHClip(IN.positionOS.xyz);
        OUT.uv = TRANSFORM_TEX(IN.uv, _MainTex);
        return OUT;
    }

    half4 frag(Varyings IN) : SV_Target
    {
        half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, IN.uv);
        return col;
    }
    ENDHLSL
}
```

## Line By Line Breakdown

- `Tags { "LightMode" = "SRPDefaultUnlit" }` — tells URP's renderer when to execute this pass. See LightMode tags below.
- `HLSLPROGRAM` / `ENDHLSL` — marks the start/end of HLSL code. URP uses `HLSLPROGRAM`, not the older `CGPROGRAM`.
- [[Pragma Directives]]
- `#include "...Core.hlsl"` — URP's core include. Replaces `UnityCG.cginc`. Provides transform helpers, macros, and built-in variables.
- `TEXTURE2D` / `SAMPLER` — URP macros for declaring textures and samplers. Replaces `sampler2D`.
- `CBUFFER_START(UnityPerMaterial)` — wraps material properties for SRP Batcher compatibility. See [[Exposed Properties]].
- [[Shader Data Structs]] — `Attributes` (vertex input) and `Varyings` (vertex-to-fragment)
- [[Vertex Stage]] — `TransformObjectToHClip` replaces `UnityObjectToClipPos`
- [[Fragment Stage]] — `SAMPLE_TEXTURE2D` replaces `tex2D`, `half4` replaces `fixed4`

## LightMode Tags

| Value | When it runs |
|-------|-------------|
| `SRPDefaultUnlit` | Default unlit pass — runs for objects with no matching LightMode |
| `UniversalForward` | Main forward lit pass |
| `ShadowCaster` | Depth pass used to render shadow maps |
| `DepthOnly` | Depth prepass |
| `Meta` | Lightmapping / GI baking |

## Related

See also: [[SubShader]] | [[Pragma Directives]] | [[Structure of a Shader File]]

See lesson: `p1-unlit` — Your first hand-written URP shader

> [!warning] Review
> - Wording: a pass with *no* LightMode tag is treated as `SRPDefaultUnlit`.
> - URP 17 (Unity 6) also uses `DepthNormals`, `MotionVectors`, `Universal2D` and `UniversalGBuffer` (deferred).
