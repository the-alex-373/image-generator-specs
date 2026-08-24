<img width="1402" height="1122" alt="347b0676-269c-4dba-b5e0-40d5469c0a68" src="https://github.com/user-attachments/assets/b853e0f0-5ea2-468f-b7e4-3d393fab1807" />
# Manual Insert — Style Spec

A portable visual style for technical illustration. Attach `style-spec-manual-insert.md` to any image request and the subject is the only thing you have to think about.

The look: clean black line art on white, uniform hairline stroke, minimal shading, red reserved exclusively for arrows and attention marks. It reads like the exploded diagram folded inside a watch box.

---

## Usage

Attach the spec file and write one line:

> Render a bike bottom bracket in this style.

That's the whole interface. The spec handles line, value, color, composition, and constraints. Your message handles subject.

The spec is locked to **one standalone image**. If you want a procedural sequence instead, you're overriding that section — say so explicitly and supply the step list:

> Override the OUTPUT FORMAT section. Render as a 5-panel grid.
> Step 1: [scene state]. [arrow instruction].
> Step 2: …

Later steps inherit earlier ones — a part removed in Step 2 stays removed in Step 3. Say that in the request if the model forgets.

---

## Writing a good subject line

- **Give real specs.** "38mm stainless field watch with a press-fit caseback" beats "a watch." Unspecified parts get smoothed into blobs.
- **Name the surface.** Bench, cloth pad, foam block, fixture. The spec requires one; naming it yourself avoids the model inventing a floating slab.
- **Name small parts you care about.** The O-ring, the retaining clip, the notch. If it isn't named, it may not survive.
- **Specify arrow anchors** when you want annotation: "red arrow tip touching the notch on the case rim," not "red arrow showing where to pry."

---

## Known behaviors

Things the spec doesn't fully pin down yet. Correct them in your request when they matter.

| Behavior | Correction |
|---|---|
| Outline drawn heavier than interior lines | "Uniform stroke includes the silhouette — outline is the same weight as interior detail" |
| "Minimal shading" read as no shading; curved surfaces go flat | "Apply light gray wash on curved and recessed surfaces to establish form" |
| Text appears when it's part of the object (logos, livery, dial printing) | The no-lettering rule targets annotation. If you also want the subject clean, say "no molded, printed, or applied text on the object itself" |
| Ground surface floats with arbitrary cut edges | "Ground plane resolves cleanly or runs to the frame edge" |
| No red at all on static subjects | See below |

### The red problem

Red is the signature, but the spec assigns it only to motion and attention. A static object has neither, so it renders black-and-white — correct per the rules, but it doesn't look like the style at a glance.

Unresolved. Two options:

1. **Accept it.** Static images are monochrome; only procedural ones carry red.
2. **Extend the convention.** Red marks the subject's single most functionally significant feature even at rest — the crown on a watch, the contact shoe on a rail car.

Option 2 keeps the style recognizable across both modes. Not yet written into the spec.

---

## Fit

Built for machined edges and assemblies with discrete parts — hardware, tools, mechanisms, instruments, vehicles, electronics. Organic forms, soft goods, and figures fight the line language.

---

## Files

- `style-spec-manual-insert.md` — the spec. This is the file you attach.
- `README.md` — this file. Reference only; don't attach it to image requests.
