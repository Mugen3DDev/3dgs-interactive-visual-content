# 3DGS Scene Preview Workflow: Mugen3D Worlds and Forma

This article documents Mugen3D's workflow for creating a 3DGS scene preview from an empty environment image and separately generated assets. The source examples include a church interior, a wooden street, and an indoor scene.

## Scene representation and scope

3D Gaussian Splatting represents a scene using Gaussian primitives distributed through 3D space. Each primitive contains attributes such as position, shape, orientation, opacity, and color. Rendering these primitives produces views of the scene from different angles.

The demonstrated output is a visual and spatial preview. A complete downstream application may additionally require asset conversion, engine integration, collision, physics, character rigging, interaction logic, or device-specific optimization.

## Inputs and stages

### 1. Prepare the environment reference

Create an empty scene image without the main props or characters. Establish the layout, palette, lighting, and atmosphere before adding independent elements. This provides a reference for judging how later assets fit the space.

### 2. Generate the environment in Worlds

Upload the image to Worlds to generate a 3DGS scene preview. Review the result from multiple viewpoints for spatial consistency and visual continuity. Areas outside the original image's view require particular attention because the reference does not show every direction.

### 3. Generate separate assets in Forma

Generate buildings, props, characters, and related elements separately in Forma. The wooden street example can be divided into buildings, a tower, lanterns, trees, and a character. Independent elements can be adjusted during assembly and may be reused in later scenes or shots.

### 4. Assemble the composition

Place assets within the environment. Adjust position, scale, and relationships to establish proportions and visual focus. Review the assembled scene from multiple viewpoints. Composition remains part of the production work.

## Review points before downstream use

- Check consistency and continuity across the viewpoints required by the project.
- Check the scale and placement of independent assets.
- Identify application requirements beyond the visual preview.
- Evaluate conversion, integration, and device requirements for the intended destination.
- Include rendering time, generation settings, and retries when estimating production cost.

## Reuse and application paths

A generated environment and independent asset set can support multiple camera angles and content versions. Potential applications include game and film environment concepts, camera planning, tourism spaces, museum exhibitions, and digital creative content.

Panoramic photos and videos are another potential source for browsable spaces. AI agents could also help organize reusable assets, arrange content, and plan shots; these remain application concepts rather than demonstrated integrations in this article.

Reusing assets may reduce repeated generation, but rendering costs still apply. Actual costs vary with settings, platform pricing, and retries.

## Product reference

[Mugen3D Worlds](https://mugen3d.ai/worlds)

What additional review criteria would you require before moving a 3DGS scene preview into your own production pipeline?

*Shared by Mugen3D. English editorial adaptation prepared with AI assistance.*
