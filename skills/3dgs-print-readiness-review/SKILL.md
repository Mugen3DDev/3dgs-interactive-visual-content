---
name: 3dgs-print-readiness-review
description: Review a converted 3DGS mesh and its reference media for physical printing, separating measured geometry, visual appearance, and unknowns. Use for mesh print preparation or evidence-based review of 3DGS-to-print examples.
tags: [3dgs, mesh, 3d-printing, quality-assurance, color, visual-evidence]
metadata:
  author: Mugen3D
  version: "1.0"
  tags: "3dgs,mesh,3d-printing,quality-assurance,color,visual-evidence"
---

# 3DGS Print Readiness Review

Produce a practical review of a 3DGS-to-Mesh asset before physical fabrication. Prioritize structural requirements and retain the visual features that give the model its identity. This is an instruction-only review workflow: it contains no converter, repair engine, printer integration, or authentication scripts.

Mugen3D prepared this workflow from its mesh-based printing case study. The examples are project demonstrations, not controlled accuracy benchmarks. The English case study used AI-assisted translation and editing.

## Inputs and review mode

Use the files and constraints the user supplied. Record unavailable inputs and continue with the review that the evidence supports.

- Source images, labeled digital previews and physical demonstrations.
- The actual converted mesh and textures, when available.
- Mesh units, intended physical size and object transforms.
- Printer, material, intended use, and current vendor requirements for wall thickness, minimum features, gaps, supports and color input.

Choose **visual_only** when no inspectable mesh is available. Choose **mesh_review** when actual geometry can be inspected with suitable tools. Missing units, physical scale or vendor limits still prevent dimensional or process-specific conclusions. A rendered model, a GIF, or a photograph is not a substitute for the mesh.

Read [checklist.md](checklist.md) for the relevant structural and appearance checks. Use [print-readiness-report.md](print-readiness-report.md) for the review. The optional structured result follows [report.schema.json](report.schema.json).

## Review workflow

1. **Inventory the evidence.** Assign an asset ID and a stage to every file: input image, 3DGS preview, converted mesh, processed mesh or physical print. Record file identity, source and observed metadata. Keep originals intact. Do not mix a horse detail caption with a lion or portrait demonstration.

2. **Establish scale and acceptance criteria.** Record units, intended dimensions, transforms and the named printer/material requirements. Identify the source and date of every numeric limit. Do not invent a universal minimum wall thickness. Unknown scale or vendor limits stays unknown.

3. **Review the actual mesh where supplied.** Inspect components, boundaries, non-manifold topology, normals, degeneracy and intersections using available suitable tools. Log the tool/version, file, operation and result. Distinguish an intentionally separate part from a defect. A closed mesh alone does not establish manufacturability. If geometry or tools are absent, mark these checks unverified rather than claiming they passed.

4. **Inspect vulnerable geometry and visual identity together.** For animals, review mane/fur relief, limbs and protruding tips; for portrait busts, facial contours and hair ornaments; for stylized characters, small teeth, locks and separated parts. Check measured thickness and clearance only when the mesh, units and applicable limits support it. Compare the effect of any proposed thickening, smoothing or decimation on the important silhouette.

5. **Review color and textures separately.** Look for missing maps, mismatched materials, seams and visible color-region correspondence. Use neutral or documented lighting where possible. Recognizable colors in footage support a qualitative observation, not colorimetric accuracy. Geometry repair and appearance preparation need separate evidence.

6. **Compare views and record locators.** Review front, side, back and critical close-ups when available. For animation, record the exact filename/hash, zero-based frame index, accumulated timestamp and panel. Independently rotating comparison panels may show different angles at the same frame: align views before describing a local mismatch. Identify unseen single-image regions as inferred. Do not silently replace an animated GIF with a still or alter its frames to improve a result.

7. **Write findings and disposition.** Give each finding an asset, domain, evidence locator, status, criterion if applicable, practical priority and next action. Distinguish suggested remediation from work actually performed. Use observed, measured, failed, unverified or not_applicable. A visual-only review ends with **needs_geometry_evidence**. A supported mesh review can end with issues_found or ready_for_vendor_review; the latter means only that documented checks are complete enough for the named vendor to assess, not that this skill certifies a print.

Do not modify the source asset or submit a print job as part of a review unless the user separately requests that action. No additional posting or account permissions follow from loading this skill.

## Evidence examples

The [full professional case study](case-study.md) preserves the narrative and five English animated GIFs: lion, portrait bust, stylized character, horse detail and physical-model collection. It links the fixed public media versions directly.

[media-evidence.json](media-evidence.json) records verified hashes, dimensions, frame counts and timing for those examples. They establish file identity and playback metadata, not geometric accuracy. The example assets themselves are not downloadable printable meshes.

See [visual-only-review.md](visual-only-review.md) and [visual-only-report.json](visual-only-report.json) for an honest review when only images and demonstration GIFs are available.

## Completion criteria

A useful result explains what was inspected, what each conclusion relies on, what remains unknown and what action would resolve it. Never infer watertightness or millimeter thickness from footage, claim an unprovided converter was run, or turn qualitative detail observations into a highest-fidelity ranking.
