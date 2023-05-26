The package comes with a lightweight outline effect.

It is based on the old technique of drawing objects twice.
While the first time it is rendered as usual, during the second pass the shader inflates the mesh along the direction of normals.
In addition, only the back faces are drawn.

Outline | No Outline
-----------|----------
![Outline](outline_images/demo_outline.jpg) | ![No Outline](outline_images/demo_no_outline.jpg)

## Outline configuration guide

### Step 1. Create an outline material

Create a new material using `DELTation/Inverted Hull Outline` shader:

![Material](outline_images/outline_material.jpg)

Here you can configure the color and the scale (i.e., thickness) of the outline.

In addition, you can toggle the `Clip Space` option.
Generally, it should be enabled to account for perspective distortion.

### Step 2. Create a layer (Optional)

If you want only specific objects to be outlined, it is necessary for them to be on a separate layer. For example, you can create a dedicated layer for objects with outlines. It is sufficient to only mark renderers with this layer.

![Layer](outline_images/layer.jpg)

### Step 3. Configure outline render pass

Locate your renderer asset.
By default, it should be named something like `UniversalRenderPipelineAsset_Renderer`.
In the Inspector of the renderer, click `Add Renderer Feature/Render Objects`

Configure your pass as in the following picture.
Note:

- Name of the pass can be any
- Material should be the one you created in `Step 1`

![Default Settings](outline_images/outline_default_settings.jpg)

If everything was done correctly, you should now see the outline in the Game View. If the effect is working but you have artifacts, consider reading through the following sections to find a solution.

### Issue 1. Outlines of objects with sharp normals get disconnected

![Outline Issue. Disconnected](outline_images/outline_issue_disconnected.jpg)
![Outline Issue. Disconnected but Fixed](outline_images/outline_issue_disconnected_fixed.jpg)

Unfortunately, this can only be fixed by smoothing normals. The simplest way to do so is to go to model import settings, set `Normals` to `Calculate`, and choose a high enough `Smoothing Angle`. This, however, impacts how objects react to lighting, thus it might not be appropriate for some use cases.


Alternatively, one can use the tool bundled with the package to fix sharp normals.
There are two modes:

- Add `SmoothedNormals` to the name of the imported model. The asset post-processor will pick up the model and compute smoothed normals. Note that the smoothed normals are written to the `UV2` vertex attribute, therefore the appearance of the object will not change. You can specify the smoothing angle by appending a number to the suffix (e.g., use `SmoothedNormals90` for 90 degrees).
- Go to `Window/URP Toon Shader/Normals Smoothing Utility` and follow the instructions. It will create a new mesh asset.

After the smoothed normals are computed, enable the `Custom Normals` option on the outline material.

Since it will apply to all objects with outlines (even those without custom normals), you may have to create another outline pass.
That is, you will have one for usual objects and another for the ones with custom normals.

### Issue 2. Outlines get through the objects

![Outline Issue. Intersection](outline_images/outline_issue_intersection.jpg)

Depending on the geometry of the objects, this can happen quite frequently.
If it is especially noticeable in your scenario, consider these workarounds:

1. Tweak `Offset Factor` property of the outline material. Note, however, that increasing it too high may introduce other artifacts.
2. Ensure objects are always on top of the outlines. The required settings are presented in the following picture (see the settings under the `Depth` checkbox):

![Alternative Settings](outline_images/outline_alternative_settings.jpg)

The second option, however, will make outlines disappear if they are rendered right on top of a skybox. Skybox is rendered after opaque geometry and will overwrite the outlines since, in this case, they do not write to the depth buffer.

