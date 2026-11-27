# Geometry, appearance and evidence checklist

Apply checks to the intended manufacturing route. This workflow concerns exterior-shape mesh fabrication; conversion to a mesh is not mandatory for every radiance-field or volumetric printing approach.

## Structural review

Begin with actual scale, transformations and intended dimensions. An unscaled mesh can support topology findings, but cannot support a physical wall-thickness decision.

For closed solid parts, examine boundary edges, non-manifold connections, inconsistent orientation and disconnected fragments. Record which part was tested and whether it is intended to be closed. A split assembly can contain multiple valid parts. Open display geometry may be intentional in the digital asset yet require a deliberate manufacturing decision.

Inspect degenerate faces and intersections. Distinguish a detected intersection from a verified failure against the chosen workflow: overlapping parts may be joined intentionally. Record test settings and the relevant region, rather than claiming that a generic repair command made the model printable.

Check the thinnest relevant walls, projecting tips, unsupported spans and gaps against the actual vendor/material limits. Record measurement method and direction. Local surface distance is not automatically wall thickness; do not compare an arbitrary nearest-neighbor distance with a printer limit.

Inspect the proposed support/base and orientation only when the printing process is specified. Do not apply unsupported overhang thresholds from another process.

## Detail retention

Name the feature and select repeatable views before comparing versions. Compare the same asset, stage and intended size. Treat smoothing, remeshing, thickening and decimation as potential tradeoffs: they can improve a structural condition while changing fine relief or separating contours.

For fur or manes, distinguish silhouette tips, surface relief and color-only texture. A dark stripe that looks like a groove in a render is not evidence of measurable relief.

For portrait busts, inspect facial proportions, nose/ear contours, hair volume, projecting ornaments and collar boundaries. For stylized characters, inspect small teeth, locks, hood edges and other discrete elements alongside their color regions.

A strong report identifies where a feature remains recognizable and where a closer view or measurable mesh is required. It does not assume every potential defect listed in a workflow actually exists.

## Appearance preparation

Record the available texture files, UVs, materials and color inputs supported by the specified print workflow. Keep geometry and appearance findings distinct. Missing texture data can affect color without making the surface non-manifold; attractive color cannot establish a solid surface.

Match lighting, exposure, viewpoint and scale before making a controlled visual comparison. In uncontrolled footage, describe recognizable color regions and visible features qualitatively. Do not report exact color error, dimensional fidelity or industry rankings without the relevant measurements and comparison protocol.

## Animation evidence

Preserve the source GIF and its original hash. State whether timestamps refer to the composed demonstration or to an original video. A time-compressed turntable is an excerpt, not proof of exhaustive angular coverage.

Use zero-based frame indices and the sum of preceding frame durations for timestamps. Variable frame timing requires accumulation; multiplying by a nominal frame rate can be wrong.

Identify the panel inside a comparison GIF. The digital and physical panels can rotate independently, so a shared timestamp does not prove a matched camera angle. Do not calculate pixel-level reconstruction errors from unregistered panels.

## Disposition

- **needs_geometry_evidence:** only media is available, or the necessary geometry/scale/criteria cannot be established.
- **issues_found:** supported findings need action before the stated preparation criteria are met.
- **ready_for_vendor_review:** the applicable documented checks have supporting evidence and unresolved issues are explicit. Vendor/process approval remains separate.

Primary background: [3D Gaussian Splatting research](https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/) and [SuGaR surface reconstruction research](https://anttwo.github.io/sugar/). These references explain representations and surface extraction; citing them does not claim that the Mugen3D examples use a particular implementation. Obtain current numerical limits from the selected printer/material vendor.
