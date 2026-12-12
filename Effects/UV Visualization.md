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
  - uv-mapping
  - debug-visualization
preview: "UV Vis.gif"
---

Visualizes the UV coordinates of a mesh as colors. Red = U axis, Green = V axis.

```cpp
Shader "Custom/UVVis"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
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
            CBUFFER_END

            struct Attributes
            {
                float4 positionOS : POSITION;
                float2 uv         : TEXCOORD0;
            };

            struct Varyings
            {
                float4 positionHCS : SV_POSITION;
                float4 col         : COLOR;
            };

            Varyings vert(Attributes IN)
            {
                Varyings OUT;
                OUT.positionHCS = TransformObjectToHClip(IN.positionOS.xyz);
                OUT.col = float4(IN.uv, 0.5, 0);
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
>![[UV Vis.gif]]

## Breakdown

The `Attributes` struct carries:
1. `float4 positionOS : POSITION` — feeds `TransformObjectToHClip` to place the vertex in clip space
2. `float2 uv : TEXCOORD0` — the UV coordinate for this vertex, remapped to color

The key line in the vertex stage:
```cpp
OUT.col = float4(IN.uv, 0.5, 0);
```

This maps the UV `(U, V)` pair into the R and G channels of the output color. The B channel is a constant `0.5`.

So for a vertex at `IN.uv = float2(0.3, 0.7)`, the output color is:
```cpp
OUT.col = float4(0.3, 0.7, 0.5, 0);
```

![[Pasted image 20230722122453.png]]

The fragment stage passes the interpolated color straight through:
```cpp
half4 frag(Varyings IN) : SV_Target
{
    return IN.col;
}
```

## Related

See also: [[Vertex Stage]] | [[Semantics]] | [[Normal Visualization]]

See lesson: `p1-vec` — Vectors and the fragment shader
See lesson: `p1-unlit` — Your first hand-written URP shader

#Effects #VertexShader
