---
type: concept
tags:
  - urp
  - structure
  - unity
  - shaderlab
topics:
  - shaderlab
  - subshader
  - render-tags
preview: 
---

A Shader object contains one or more SubShaders. SubShaders let you define different GPU settings and shader programs for different hardware, render pipelines, and runtime settings.

Inside the SubShader block, we can:
- Assign a [**LOD**](https://docs.unity3d.com/Manual/LevelOfDetail.html) value using the `LOD` block.
- Assign key-value pairs of data using the `Tags` block.
- Add GPU instructions or shader code using ShaderLab commands.
- Define one or more Passes using the `Pass` block.
- Specify package requirements using the `PackageRequirements` block.

## URP SubShader Tags

The `"RenderPipeline" = "UniversalPipeline"` tag is **required** for URP. Without it, Unity may run the SubShader on the wrong pipeline.

| Tag | Value | Purpose |
|-----|-------|---------|
| `RenderPipeline` | `UniversalPipeline` | Marks this SubShader as URP-only |
| `RenderType` | `Opaque` / `Transparent` / `TransparentCutout` | Used by replacement shaders and some effects |
| `Queue` | `Geometry` / `AlphaTest` / `Transparent` | Render queue order |
| `IgnoreProjector` | `True` | Opt out of projectors |

```cpp
Shader "Custom/URPExample"
{
    SubShader
    {
        Tags 
        { 
            "RenderType"     = "Opaque"
            "RenderPipeline" = "UniversalPipeline"
            "Queue"          = "Geometry"
        }
        LOD 100

        Pass
        {
            Name "ForwardLit"
            Tags { "LightMode" = "UniversalForward" }

            // HLSL code here
        }
    }

    // Optional fallback for non-URP pipelines
    // FallBack "Hidden/Universal Render Pipeline/FallbackError"
}
```

>[!tip] Multiple SubShaders
>You can include a Built-in RP SubShader (without the `RenderPipeline` tag) as a fallback after the URP SubShader. Unity will pick the first compatible one.

## Related

See also: [[Pass]] | [[Shaders in Unity]] | [[Structure of a Shader File]]

See lesson: `p1-unlit` — Your first hand-written URP shader

> [!warning] Review
> - `RenderType` mainly serves replacement shaders, and `IgnoreProjector` serves Projectors — both Built-in RP features that URP doesn't support. The tags are harmless, just mostly unused in URP.
