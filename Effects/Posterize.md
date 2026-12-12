---
type: effect
tags:
  - urp
  - effects
  - unity
  - hlsl
  - effect
topics:
  - fragment-shader
  - color-quantization
  - post-processing
preview: 
---

Quantizes each color channel to a fixed number of discrete steps, giving the output a stylized, flat-color look.

## Concept

$$\text{posterized} = \frac{\lfloor value \times steps \rfloor}{steps}$$

In HLSL: `floor(col.rgb * _Steps) / _Steps`

Apply per-channel for full-color posterize, or apply to luminance only for a toon-shade look.

## Shader

```cpp
Shader "Custom/Posterize"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
        _Steps   ("Steps", Int) = 4
    }
    SubShader
    {
        Tags 
        { 
            "RenderType"     = "Opaque"
            "RenderPipeline" = "UniversalPipeline"
        }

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
                int    _Steps;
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
                col.rgb = floor(col.rgb * _Steps) / _Steps;
                return col;
            }
            ENDHLSL
        }
    }
}
```

>[!example]- Output
>

## Parameters

| Property | Type | Effect |
|----------|------|--------|
| `_MainTex` | `2D` | Source texture |
| `_Steps` | `Int` | Number of discrete color levels per channel |

## Notes

- Low step counts (2–4) give the most dramatic effect
- To apply to luminance only: `float lum = dot(col.rgb, float3(0.299, 0.587, 0.114));` then posterize `lum` and remap back
- Combine with outline or edge detection for a full cel-shade look

## Related

See also: [[Fragment Stage]] | [[Exposed Properties]]

See lesson: `p2-toon` — Toon shading with outlines
See lesson: `p4-post` — Your own post-processing

> [!warning] Review
> - The Output callout is empty — no image yet.
> - `_Steps ("Steps", Int)` with `int _Steps` in HLSL: `Int` is float-backed; `Integer` matches an HLSL `int` (see [[Exposed Properties]]).
> - This is a material shader; a screen-wide posterize would be a post-process (Renderer Feature / full-screen pass).

#Effects
