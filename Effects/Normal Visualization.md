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
  - normals
  - debug-visualization
preview: "Normals Vis.gif"
---

Visualizes the surface normals of a mesh as colors. Useful for debugging normal data and understanding how normals are oriented.

```cpp
Shader "Custom/NormalVis"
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
                OUT.positionHCS = TransformObjectToHClip(IN.positionOS.xyz);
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
>![[Normals Vis.gif]]

## Breakdown

The `Attributes` struct carries:
1. `float4 positionOS : POSITION` — feeds `TransformObjectToHClip` for clip-space placement
2. `float3 normalOS : NORMAL` — the object-space surface normal at this vertex, used to drive color

The key line:
```cpp
OUT.col = float4(IN.normalOS, 0.0) * 0.5 + 0.5;
```

Surface normals range from $-1$ to $+1$ per component. Colors must be in $[0, 1]$.

The remapping $\times 0.5 + 0.5$ converts the range:
$$-1 \leq x \leq 1 \quad\rightarrow\quad 0 \leq x \leq 1$$

So for a vertex with `IN.normalOS = float3(0.36, -0.52, 0.81)`, the resulting color is:
```cpp
OUT.col = float4(0.36, -0.52, 0.81, 0.0) * 0.5 + 0.5;
// → float4(0.68, 0.24, 0.905, 0.5)
```

![[Pasted image 20230722140644.png]]

>[!note] Other examples
>The same technique applies to tangents and binormals — just add the field with the appropriate semantic:
>>[!example]- Tangent visualization
>>Add `float4 tangentOS : TANGENT;` to `Attributes` and use `IN.tangentOS.xyz` in place of `IN.normalOS`:
>>![[Tangents Vis.gif]]

## Related

See also: [[Vertex Stage]] | [[Semantics]] | [[UV Visualization]]

See lesson: `p3-nrm` — Normal mapping in URP

#Effects #VertexShader
