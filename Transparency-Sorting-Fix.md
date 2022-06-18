When working with complex transparent objects, you may encounter sorting issues.
This happens because the order in which the parts of mesh are drawn is not under your control; therefore, it can be arbitrary.

Sorting Issue | Sorting Issue Fixed
-----------|----------
![Sorting Issue](transparency_sorting_fix_images/sorting_problem.jpg) | ![Sorting Issue Fixed](transparency_sorting_fix_images/sorting_problem_fixed.jpg)

It is possible to fix via the so-called Depth Pre-Pass.
It means that even though the object is transparent, we can write it to the depth buffer to ensure only the top-most geometry will be drawn during the transparent pass.

To enable the Depth Pre-Pass, locate your renderer asset.
By default, it should be named `UniversalRenderPipelineAsset_Renderer`.

In the Inspector, click `Add Renderer Feature/Render Objects`.
Configure the pass as follows. Note:

- The name of the pass can be any.
- You can set the `Layer Mask` to limit the effect to certain objects only.
- The `LightMode Tags` should be exactly like specified. `DepthOnly` is the name of the pass, which is implemented to only write to depth buffer.

![Depth Pre-Pass](transparency_sorting_fix_images/depth_pre_pass.jpg)