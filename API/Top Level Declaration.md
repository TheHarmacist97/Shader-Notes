---
type: concept
tags:
  - urp
  - structure
  - unity
  - shaderlab
topics:
  - shaderlab
  - shader-inspector
preview: "Hierarchy 1.png"
---

The first line in a Unity shader declares its hierarchy in the shader inspector and its name.
A shader declared as `Shader "Custom/Example"` will be in the Custom folder of the shader inspector and will be named `Example`.

> [!caution] New Shaders
> Newly created shaders will be created under the `Hidden` folder. Unity will not display the `Hidden` folder, so remember to change this.

![[Hierarchy 1.png]]
![[Hierarchy 2.png]]

>[!Tip] Shader Hierarchy Management
> You can make subfolders by extending the declaration:
> `Shader "Custom/SubFolder/Example"`

>[!info] URP Note
> The top-level declaration is identical between Built-in RP and URP — the name/hierarchy system is part of ShaderLab and does not change. What changes is inside the SubShader and Pass blocks.

## Related

See also: [[Structure of a Shader File]] | [[Exposed Properties]] | [[SubShader]]

See lesson: `p1-unlit` — Your first hand-written URP shader

> [!warning] Review
> - Check the "Hidden" note in Unity 6: the Create > Shader templates name new shaders e.g. `Unlit/NewUnlitShader`; only shaders whose name starts with `Hidden/` are left out of the shader menu.
