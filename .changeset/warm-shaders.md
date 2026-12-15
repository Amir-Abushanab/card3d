---
"@card3d/core": patch
---

A card's shaders compile in the background before it is first built. On a cold shader cache (a first visit, a browser or driver update) wgpu's synchronous pipeline creation held every frame on the page; the stage is now built once on a throwaway canvas (on WebGPU with a device of its own, not the page's), its pipelines going to `createRenderPipelineAsync` (WebGPU) or `KHR_parallel_shader_compile` (WebGL), so the real stage finds them compiled. On a fast Mac the worst cold frame drops by about 100–200 ms on either backend; most of what's left is the GPU device starting and the design's images uploading.
