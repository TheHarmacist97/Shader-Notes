---
type: effect
tags:
  - urp
  - effects
  - unity
  - hlsl
  - effect
topics:
  - vertex-shader
  - vertex-animation
  - sine-wave
preview: "Wavy.gif"
---

Animates vertices using a sine wave to produce a continuous wavy/skewing motion. Demonstrates live vertex transformation using `_Time`.

```cpp
Shader "Custom/VertexSkew"
{
    Properties
    {
        _MainTex   ("Texture", 2D) = "white" {}
        _Speed     ("Animation Speed", Float) = 1.0
        _Frequency ("Skew Frequency", Float) = 1.0
        _Scale     ("Skew Scale", Float) = 1.0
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
                float  _Speed;
                float  _Frequency;
                float  _Scale;
            CBUFFER_END

            struct Attributes
            {
                float4 positionOS : POSITION;
                float3 normalOS   : NORMAL;
            };

            struct Varyings
            {
                float4 positionHCS : SV_POSITION;
                float4 col         : COLOR;
            };

            Varyings vert(Attributes IN)
            {
                Varyings OUT;
                float4 clipPos = TransformObjectToHClip(IN.positionOS.xyz);
                clipPos.x += sin(_Time.y * _Speed + IN.positionOS.y * _Frequency) * _Scale;
                OUT.positionHCS = clipPos;
                OUT.col = float4(IN.normalOS, 0.0) * 0.5 + 0.5;
                return OUT;
            }

            half4 frag(Varyings IN) : SV_Target
            {
                return IN.col;
            }
            ENDHLSL
        }
    }
}
```

>[!example]- Output
>![[Wavy.gif]]
>
>![[Wavy UV.gif]]

## Breakdown

Three exposed parameters control the wave:

| Property | Effect |
|----------|--------|
| `_Speed` | How fast the wave animates |
| `_Frequency` | How tight the waves are (higher = more waves) |
| `_Scale` | Amplitude — how far vertices deviate |

The wave line:
```cpp
clipPos.x += sin(_Time.y * _Speed + IN.positionOS.y * _Frequency) * _Scale;
```

- `_Time.y` — Unity's built-in time `float4`: `(t/20, t, t*2, t*3)`, where `t` is time since level load. We use `_Time.y` (raw seconds).
- `IN.positionOS.y` — the object-space Y position of the vertex. Using it as a phase offset staggers the sine value per vertex height, creating wave peaks rather than a uniform side-to-side sway.

>[!tip]
>We apply the offset to `IN.positionOS.y` (object space), **not** to clip-space Y. Clip-space coordinates shift with the camera view vector and object position, which would cause rapid warping artifacts whenever the camera moves.

>[!note] Variations to try
>Replace `IN.positionOS.y` with other variables to get different motion:
>- `IN.positionOS.x` or `IN.positionOS.z`
>- `SV_VertexID` divided by total vertex count — smooth progressive wave along vertex order
>- `length(IN.positionOS.xyz)` — radial waves from the object's origin

## Related

See also: [[Vertex Stage]] | [[Exposed Properties]] | [[Normal Visualization]]

See lesson: `p1-wave` — Vertex animation

> [!warning] Review
> - Adding to `clipPos.x` happens before the perspective divide, so the shift is in screen terms, shrinks with distance (÷ w) and ignores the object's rotation/scale. Displacing `positionOS` before `TransformObjectToHClip` is the usual approach.
> - The tip mixes the phase input (`positionOS.y`) with the displaced axis (`clipPos.x`); worth rewording.
> - The `SV_VertexID` variation needs the vertex count passed in, e.g. `_VertexCount` from [[Material API]].

#Effects #VertexShader
