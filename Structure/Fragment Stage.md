---
type: concept
tags:
  - urp
  - structure
  - unity
  - hlsl
topics:
  - hlsl
  - fragment-shader
  - texture-sampling
preview:
---

The **Fragment Stage** (also called the Pixel Shader) is the programmable shader stage that determines the final color of each pixel rendered to the screen.

After the vertex stage transforms vertices and the rasterizer interpolates values across the triangle, the fragment shader runs once per pixel the triangle covers.

## Inputs

The fragment shader receives an interpolated `Varyings` struct. Each field has been linearly interpolated by the rasterizer across the three vertices of the triangle.

```cpp
half4 frag(Varyings IN) : SV_Target
{
    // IN contains interpolated values from the vertex stage
}
```

`SV_Target` marks the return value as the render target output (the final pixel color).

## Texture Sampling

In URP, textures are declared with `TEXTURE2D`/`SAMPLER` macros and sampled with `SAMPLE_TEXTURE2D`:

```cpp
// Declarations (in Pass scope, outside CBUFFER)
TEXTURE2D(_MainTex);
SAMPLER(sampler_MainTex);

// Sampling (in frag)
half4 col = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, IN.uv);
```

| Built-in RP | URP |
|-------------|-----|
| `sampler2D _Tex` | `TEXTURE2D(_Tex); SAMPLER(sampler_Tex);` |
| `tex2D(_Tex, uv)` | `SAMPLE_TEXTURE2D(_Tex, sampler_Tex, uv)` |
| `fixed4` | `half4` |
| `fixed` | `half` |

## Common Operations

### Color Manipulation
```cpp
col.rgb = 1 - col.rgb;                     // invert
col.rgb *= _Color.rgb;                     // tint
col.a   = saturate(col.a);                 // clamp alpha to [0, 1]
col.rgb = lerp(col.rgb, target.rgb, t);    // blend
```

### Hard and Soft Thresholds
```cpp
half edge   = step(0.5, value);              // 0 below, 1 above — hard edge
half smooth = smoothstep(0.4, 0.6, value);   // smooth 0→1 transition
```

### Math Helpers
```cpp
half v = saturate(x);   // clamp to [0, 1]
half v = abs(x);
half v = frac(x);       // fractional part, useful for tiling patterns
half v = floor(x);
half v = pow(x, n);
half v = dot(a, b);     // dot product — core to lighting math
```

## Precision: `half` vs `float`

URP shaders use `half` (16-bit) instead of `fixed` (10-bit). Use `half` for colors and most fragment math — it's faster on mobile and still precise enough. Use `float` when you need full 32-bit precision (e.g., world-space positions).

## Output

The return value is a `half4` RGBA color written to the active render target.

See also: [[Vertex Stage]] | [[Shader Data Structs]] | [[Pass]]

## Related

See also: [[Posterize]] | [[UV Visualization]]

See lesson: `p1-unlit` — Your first hand-written URP shader
See lesson: `p1-dot` — Dot products, step and smoothstep

> [!warning] Review
> - `fixed` was roughly 11-bit and now maps to `half`/`float` on modern platforms; on most desktop GPUs `half` runs at 32-bit anyway, so the speed gain is mainly on mobile.
> - The Math Helpers snippet redeclares `half v` several times — fine as illustration, but it won't compile as one block.

#FragmentShader
