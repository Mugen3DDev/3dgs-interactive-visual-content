# Visual-only review of the Mugen3D demonstration media

Mode: **visual_only**  
Disposition: **needs_geometry_evidence**

This example uses the fixed public versions listed in [media-evidence.json](media-evidence.json). It reviews three sampled frames from each GIF: first, middle and last. Sampling provides concrete visual locators; it is not a complete frame-by-frame or all-angle inspection.

No converted mesh, texture package, physical scale, printer model or material specification is included in this evidence set. No mesh tool was run. Structural printability and numerical fidelity therefore remain unverified.

## What the sampled media supports

The lion comparison shows the same labeled asset across an input image, digital preview and physical demonstration. At frame 45 (4,500 ms), the mane and body silhouette are recognizable in the digital and physical panels. Their angles differ, so this is not a registered comparison or a dimensional measurement.

The portrait comparison shows red-and-gold collar regions, a dark hair mass and projecting floral ornaments. Frames 0 and 89 (0 and 8,900 ms) show frontal or three-quarter physical views. This supports qualitative feature recognition, not exact color matching, ornament thickness or a claim that every petal was reproduced.

The character comparison contains a green hood/clothing region and pale hair locks. Frame 45 (4,500 ms) shows a side/three-quarter physical view. The source, digital and print views are independently presented; local differences require viewpoint alignment before evaluation.

The horse detail GIF is a physical close-up, not a three-way input/digital/print comparison. Frames 0, 30 and 59 (0, 3,000 and 5,900 ms) show different views of projecting mane tips and separated silhouette contours. They do not establish the minimum thickness or strength of those features.

The collection GIF shows lion, portrait and character physical views at frames 0, 40 and 79 (0, 4,000 and 7,900 ms). It is labeled as time-compressed turntable footage. It supports a multi-view presentation, not a calibrated full rotation.

## What must stay unverified

Watertightness, boundary/non-manifold edge counts, self-intersections, normals, minimum wall thickness, clearances, dimensions, texture/UV correctness and process-specific support requirements cannot be established from these GIFs. Printed objects appearing in footage do not establish that a newly supplied mesh is identical to the printed version.

Single-image back and occluded regions also lack complete source-view evidence. Visible back views can be reviewed for coherence, but they cannot be labeled recovered ground truth.

## Next useful actions

Obtain the actual mesh and textures with units and target dimensions. Obtain the selected vendor/material limits. Inspect topology and vulnerable regions, record measurements with method and unit, then review any repair or decimation against repeatable detail views. Only then determine whether the asset is ready for the named vendor's review.

The companion [structured report](visual-only-report.json) demonstrates these evidence boundaries without pretending the missing geometry was inspected.
