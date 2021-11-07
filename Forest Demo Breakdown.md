# Forest Demo Breakdown

This pages describes the major points about how the forest demo was created.

## Ramp

Alpha channel of Shadow Tint controls the strength of diffuse attenuation.

Alpha=100% | Alpha=50%
-----------|----------
![Alpha=100%](forest_demo_images/shadow_tint_alpha100.png) | ![Alpha=50%](forest_demo_images/shadow_tint_alpha50.png)

Ramp Threshold controls where the shadow should start.

Ramp Threshold=0.187 | Ramp Threshold=-0.23
-----------|----------
![Ramp Threshold=0.187](forest_demo_images/ramp_threshold_0_187.png) | ![Ramp Threshold=-0.23](forest_demo_images/shadow_tint_alpha50.png)

Ramp Smoothness controls the rate at which bright area changes into dark.

Ramp Smoothness=0.713 | Ramp Smoothness=0.11
-----------|----------
![Ramp Smoothness=0.713](forest_demo_images/ramp_smoothness_0_713.png) | ![Ramp Smoothness=0.11](forest_demo_images/shadow_tint_alpha50.png)

The shader supports triples ramps out of the box (Triple Ramp toggle). The position of the second step is also controllable.

Double Ramp | Triple Ramp
-----------|----------
![Double Ramp](forest_demo_images/shadow_tint_alpha50.png) | ![Triple Ramp](forest_demo_images/triple_ramp.png)

## Rim

Rim toggle allows to enable rim (Fresnel) reflections.

Rim On | Rim Off
-----------|----------
![Rim On](forest_demo_images/rim.png) | ![Rim Off](forest_demo_images/no_rim.png)

Rim color supports HDR, which can be used for bloom. To implement bloom, one should:

- Enable `HDR` in `UniversalRenderPipelineAsset`
- Enable `Post Processing` toggle on camera
- Add `Volume` component to camera, create a profile
- Click `Add Override/Post Processing/Bloom` and configure bloom's parameters
  - [Bloom parameters documentation](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@13.1/manual/post-processing-bloom.html)

Bloom Off | Bloom On
-----------|----------
![Bloom Off](forest_demo_images/rim.png) | ![Bloom On](forest_demo_images/triple_ramp.png)

## Environment Lighting

By default, shader applied environment lighting to objects. However, it's intensity should be configured to avoid overexposed image.

Intensity Multiplier=0 | Intensity Multiplier=0.14 | Intensity Multiplier=1
-----------|----------|----------
![Intensity Multiplier=0](forest_demo_images/env_lighting_0.png) | ![Intensity Multiplier=0.14](forest_demo_images/env_lighting_0_14.png) | ![Intensity Multiplier=1](forest_demo_images/env_lighting_1.png)

## Additional Lights

Additional Lights are enabled by default in the shader. Make sure they are enabled in `UniversalRenderPipelineAsset`. Additional lights use the same ramp that is used for the main light.

## SSAO

Screen Space Ambient Occlusion is an image effect that adds shadows near objects' intersections (such areas are assumed to "trap" light rays). The toon shader supports URP's SSAO out of the box. Documentation for SSAO is available [here](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@13.1/manual/post-processing-ssao.html).

SSAO On
![SSAO On](forest_demo_images/env_lighting_0_14.png)

SSAO Off
![SSAO Off](forest_demo_images/ssao_off.png)

## Outline

The demo relies on [UnityFx.Outline](https://github.com/Arvtesh/UnityFx.Outline) package. More details on how to configure it for URP are available in the [official README](https://github.com/Arvtesh/UnityFx.Outline#integration-with-universal-render-pipeline-urp).

Outline On
![]Outline On(forest_demo_images/env_lighting_0_14.png)

Outline Off
![Outline Off](forest_demo_images/no_outline.png)
