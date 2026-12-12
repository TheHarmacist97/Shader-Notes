---
type: API
tags:
  - unity
  - urp
  - api
  - csharp
topics:
  - material-properties
  - materialpropertyblock
  - srp-batcher
preview: "Global Material Update.gif"
---
Parameters controlling the output of a shader can be modified at runtime by referencing the material attached to an object. The properties commonly updated are:
- Texture
- Float
- Vector
- Color

## 3 Ways to Update Exposed Properties

### 1. Material Asset Update

Update the property on the shared material asset directly. This applies to **every object** using that material.

```csharp
public class VertexCount : MonoBehaviour
{
    [SerializeField] private Material objectMat; // set in editor
    void Start()
    {
        Mesh mesh = GetComponent<MeshFilter>().mesh;
        objectMat.SetFloat("_VertexCount", mesh.vertexCount);
    }
}
```

Use `Renderer.sharedMaterial` to get the shared material reference from a GameObject without instancing it.

![[Global Material Update.gif]]

### 2. Material Instance Update

Instancing the material with `Renderer.material` (instead of `Renderer.sharedMaterial`) creates a per-object copy. Changes are localized to that object only.

```csharp
private void OnValidate()
{
    if (objectMat != null)
    {
        objectMat.SetColor("_Color", color);
    }
    else
    {
        objectMat = GetComponent<Renderer>().material; // creates instance
    }
}
```

![[Instanced Material Update.gif]]

### 3. MaterialPropertyBlock

Use when you want multiple objects to share the same material but with slightly different property values — without creating per-object material instances.

```csharp
public class ColorPropertySetter : MonoBehaviour
{
    public Color MaterialColor;
    MaterialPropertyBlock propertyBlock;

    void OnValidate()
    {
        if (propertyBlock == null) propertyBlock = new MaterialPropertyBlock();
        Renderer renderer = GetComponentInChildren<Renderer>();
        propertyBlock.SetColor("_Color", MaterialColor);
        renderer.SetPropertyBlock(propertyBlock);
    }
}
```

>[!warning] URP: MaterialPropertyBlock breaks the SRP Batcher
>In URP, the **SRP Batcher** is the primary batching mechanism. It requires all material data to live in a `CBUFFER_START(UnityPerMaterial)` block in the shader.
>
>Setting a `MaterialPropertyBlock` on a renderer **bypasses the SRP Batcher** for that object, falling back to per-object draw calls.
>
>**Tradeoff:**
>- SRP Batcher: best for large numbers of objects with identical material data
>- `MaterialPropertyBlock`: necessary when objects share a material but need per-object variation (e.g., unique colors). Combine with `#pragma multi_compile_instancing` and GPU instancing for high object counts.

## API Reference

| Method | Description |
|--------|-------------|
| `material.SetFloat("_Name", value)` | Set a float property |
| `material.SetInt("_Name", value)` | Set an int property |
| `material.SetColor("_Name", color)` | Set a Color property |
| `material.SetTexture("_Name", tex)` | Set a Texture property |
| `material.SetVector("_Name", vec)` | Set a Vector4 property |
| `material.GetFloat("_Name")` | Read a float property |
| `renderer.material` | Get/create a per-instance material |
| `renderer.sharedMaterial` | Get the shared material asset |
| `renderer.SetPropertyBlock(block)` | Apply a MaterialPropertyBlock |

See also: [[Exposed Properties]]

## Related

See also: [[Pass]]

See lesson: `p1-tex` — Properties, textures and time

> [!warning] Review
> - Example 1: `GetComponent<MeshFilter>().mesh` creates a mesh copy; `sharedMesh` reads it without copying.
> - Calling `renderer.material` inside `OnValidate` (edit mode) leaks material instances and logs a warning; it's normally done at runtime.
> - Per-instance values with GPU instancing also need `UNITY_INSTANCING_BUFFER_START/END` in the shader, not only `multi_compile_instancing`.
