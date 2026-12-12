---
type: API Reference
tags:
  - urp
  - structure
  - unity
  - hlsl
topics:
  - hlsl
  - shader-compilation
  - shader-variants
preview:
---

## `#pragma` Directives

1. `#pragma vertex vert` — direction to compile `vert` as the vertex shader
2. `#pragma fragment frag` — direction to compile `frag` as the fragment shader

The names `vert` and `frag` are user-defined; just match them to the actual function names.

#### Other stage directives

- `#pragma geometry name` — compile `name` as a DX10 geometry shader. Automatically enables `#pragma target 4.0`.
- `#pragma hull name` — compile `name` as a DX11 hull shader. Automatically enables `#pragma target 5.0`.
- `#pragma domain name` — compile `name` as a DX11 domain shader. Automatically enables `#pragma target 5.0`.

## URP-Specific Directives

### Shader Variants
```cpp
// Declare a keyword set — each combination compiles a separate variant
#pragma multi_compile _ _MAIN_LIGHT_SHADOWS _MAIN_LIGHT_SHADOWS_CASCADE
#pragma multi_compile _ _ADDITIONAL_LIGHTS_VERTEX _ADDITIONAL_LIGHTS
#pragma multi_compile_fog
```

`multi_compile` compiles ALL combinations. Use `shader_feature` instead for features toggled only via material keywords (unused variants are stripped at build time):
```cpp
#pragma shader_feature _ALPHATEST_ON
```

### Instancing
```cpp
#pragma multi_compile_instancing
```
Required to support GPU Instancing on this pass.

>[!example]- Miscellaneous Pragma Directives
>- `#pragma target name` — shader target level to compile to (e.g. `3.5`, `4.5`).
>- `#pragma only_renderers names` — compile only for the listed graphics APIs.
>- `#pragma exclude_renderers names` — skip the listed graphics APIs.
>- `#pragma enable_d3d11_debug_symbols` — generate DX11 debug info for use with Visual Studio Graphics Debugger.

>[!warning] `#pragma` differences from Built-in RP
>In URP, do **not** use `#pragma prefer_hlslcc gles` or `#pragma glsl` — URP handles cross-compilation via its own abstraction layer.

## Related

See also: [[Pass]] | [[Structure of a Shader File]]

See lesson: `p1-unlit` — Your first hand-written URP shader

> [!warning] Review
> - `#pragma prefer_hlslcc gles` appeared in URP's own shaders until ~2021; in Unity 6 it's obsolete/unneeded rather than forbidden.
> - URP 17's main-light shadow keywords also include `_MAIN_LIGHT_SHADOWS_SCREEN`, and Forward+ adds its own keywords — compare with `Lit.shader` in your URP package.
