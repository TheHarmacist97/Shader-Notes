---
type: index
tags:
  - unity
  - urp
---
# Shader Notes — Index

Notes on writing shaders in Unity URP, grouped by folder in reading order.

## Lessons
One note per lesson, in `Lessons/`, made from `Templates/Lesson`. Name: `<lesson-id> <Title>`.

## Structure — how a shader is put together
1. [[Shaders in Unity]] — the Shader object, SubShaders and Passes
2. [[Structure of a Shader File]] — a minimal URP shader, block by block
3. [[Shader Data Structs]] — `Attributes` and `Varyings`
4. [[Semantics]] — what `POSITION`, `TEXCOORD0`, `SV_Target` mean
5. [[Vertex Stage]] — per-vertex work and transforms
6. [[Fragment Stage]] — per-pixel colour and texture sampling

## API — ShaderLab blocks and C# access
1. [[Top Level Declaration]] — shader name and menu path
2. [[Exposed Properties]] — the `Properties` block and the SRP Batcher CBUFFER
3. [[SubShader]] — tags, LOD, URP pipeline tag
4. [[Pass]] — `HLSLPROGRAM` and LightMode tags
5. [[Pragma Directives]] — stages, variants, instancing
6. [[Material API]] — setting properties from C#

## Effects
- [[UV Visualization]]
- [[Normal Visualization]]
- [[Vertex Skewing]]
- [[Posterize]]

## Other
- `Attachments/` — images and GIFs embedded in the notes
- `Templates/` — Obsidian templates folder (`Lesson` for lesson notes)
- [[Base.base]] — table / card view of all notes
