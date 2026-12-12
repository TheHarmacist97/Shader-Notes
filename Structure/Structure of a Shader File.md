---
type: concept
tags:
  - urp
  - structure
  - unity
  - shaderlab
  - hlsl
topics:
  - shader-object
  - shaderlab
preview: 
---

A minimal URP shader looks like this:

```cpp
Shader "Custom/Example"
{
    Properties
    {
        _MainTex ("Texture", 2D) = "white" {}
    }
    SubShader
    {
        Tags 
        { 
            "RenderType"      = "Opaque"
            "RenderPipeline"  = "UniversalPipeline"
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
                col.rgb = 1 - col.rgb; // invert
                return col;
            }
            ENDHLSL
        }
    }
}
```

We can break it down into fundamental elements:

1. Shader name and location `Shader "Custom/Example"` — [[Top Level Declaration]]
2. Exposed Properties `Properties{...}` — [[Exposed Properties]]
3. SubShader with URP tags `SubShader{...}` — [[SubShader]]
4. Pass with LightMode tag `Pass{...}` — [[Pass]]

## Related

See also: [[Shaders in Unity]] | [[Pragma Directives]] | [[Shader Data Structs]] | [[Vertex Stage]] | [[Fragment Stage]]

See lesson: `p1-unlit` — Your first hand-written URP shader
