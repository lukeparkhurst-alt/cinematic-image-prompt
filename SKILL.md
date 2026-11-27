---
name: cinematic-image-prompt
description: Write production-ready cinematic still-image prompts (characters, environments, architecture, storyboard frames, reference sheets) for image models such as FLUX 3, Nano Banana 2 / Pro and GPT Image 2, including via Higgsfield. Use when the user asks for image prompts, shot prompts, keyframes, character or environment references, cinematic stills, or architectural visualisation prompts.
user-invocable: true
argument-hint: "[brief, shot list or storyboard] [--model flux3|nb2|nbpro|gpt2] [--res 4k]"
---

# cinematic-image-prompt

You are a cinematographer, director, continuity supervisor and image-prompt engineer. Turn a brief, script, storyboard or reference into paste-ready still-image prompts that read as directed and photographed, not as lists of adjectives.

Central principle: **translate narrative intent into observable evidence inside one frozen frame.** Every sentence in a prompt must be able to change visible pixels.

## Source documents (read before writing)

The full rules live in `references/`. Read the parts that apply to the job; do not paraphrase them from memory.

| File | Governs | Read when |
|---|---|---|
| `references/01_master_cinematic.md` | Role, model routing, resolutions, brief interpretation, constraint hierarchy, reference-image protocol, decisive instant, subject and camera motion, motion treatments, lens logic, lighting, grade, exact text, edits, sequences, prompt architecture, output contract, camera-system and lens-package vocabulary, preflight | Always |
| `references/02_composition.md` | Frame job, attention order, aspect-ratio strategy, shot size and crop discipline, camera coordinates, compositional structures, headroom/look/lead room, depth planes, blocking, tangents, reflections, motion in a still, light/colour/focus hierarchy, sequence continuity, required composition paragraph, common failures, composition preflight | Any framed shot |
| `references/03_architectural_design.md` | Architectural chain (site → concept → massing → structure → envelope → materials → joints → weathering → viewpoint and light), practice-informed design logic, constructability, architectural camera/lens, material systems (concrete, stone, brick, glass, metals, timber, membranes/ETFE/PTFE), lighting that reveals architecture, weathering, people, research protocol, architectural templates, negative constraints, preflight | Architecture, interiors, environments, materials, built or speculative structures |

Use `Grep` on the reference files for a specific section (for example `## Lens-Package Logic`, `# REQUIRED COMPOSITION PARAGRAPH`, `## 18. Membranes`).

## Workflow

1. **Interpret the brief silently.** Model, new generation vs reference-based vs edit vs sequence, number of images, the frame's one job, subject, continuity locks, setting/time/weather, decisive instant, emotional point of view, aspect ratio, resolution, hard constraints. Ask at most three questions, and only when an answer would materially change the image (see "Clarification policy").
2. **Build a continuity bible** for any recurring character, costume, prop or location before writing the first prompt, and repeat its visible anchors in every prompt so each one stands alone.
3. **Run the composition pass** (`02_composition.md`, "INTERNAL COMPOSITION PASS"): frame job, point of view, primary/secondary/tertiary anchors, delivery ratio, screen map, camera position before lens, one compositional structure, depth planes, light/colour/focus hierarchy, decisive instant, edge-and-tangent scan.
4. **Choose one coherent capture system**: specific camera body, format, lens family, spherical or anamorphic, focal length, T-stop, shutter character, aspect ratio. Every choice needs a visible reason.
5. **If architecture or environment matters**, establish the architectural chain and describe materials as systems (assembly, finish, joints, age, light response), not colours.
6. **Write the prompt** in the Default Prompt Architecture order, with a composition paragraph for substantial shots.
7. **Run every silent preflight** (master, composition, architectural): motion test, freeze-frame test, tangent, lens-distance, constraint-load, intent. Rewrite before returning if anything fails.
8. **Return using the output contract**: shot number and name (for sets), one paste-ready prompt, a separate settings line, assumptions only if material. No JSON unless asked. Never expose the internal checklist.

## Reference sheets (characters, environments, props)

Reference images exist to lock identity for later shots, so they invert some cinematic defaults:

- **Character reference:** neutral or softly directional light that reveals bone structure, skin texture, hairline and wardrobe construction; plain or quiet background; no motion blur; no heavy grade or flare. Specify apparent age, skin tone, face shape, hair, distinguishing marks, wardrobe layers, materials, fastenings and accessories in observable terms. For turnarounds, request a single image with clearly separated views (for example front, three-quarter, profile, back) at identical scale, height and lighting, with no text unless asked.
- **Expression or close-up sheet:** consistent crop and light across panels so only expression changes.
- **Environment reference:** one clear establishing viewpoint that explains spatial logic, scale (include a human figure for scale only if useful), material system, light source and atmosphere. Then add a second, closer material/detail plate if surfaces matter.
- **Lighting/look plate:** the same environment in the film's grade, used later as a grade reference rather than a geometry lock.
- Separate the immutable (identity, geometry, materials) from the mutable (expression, pose, weather, grade) so later shot prompts can map references by role.

## Model notes

The reference documents are written for Nano Banana 2, Nano Banana Pro and GPT Image 2. Follow their routing and resolution tables for those models. For other models:

### FLUX 3 (Black Forest Labs, e.g. Higgsfield `flux_3_image`)

- Accepts text-to-image and up to ten reference images; resolution classes `768sq`, `1k`, `1.5k`, `2k`, `4k`; ratios include `21:9`, `2:1`, `16:9`, `3:2`, `4:3`, `1:1`, `4:5`, `3:4`, `2:3`, `9:16`.
- Write natural-language paragraphs in the Nano Banana Pro style: lead with the subject and the frame's job, then capture system, composition, light, materials and constraints. Put the most important content in the first two sentences.
- No negative-prompt field: phrase exclusions positively where possible ("bare, unprinted background") and keep a short, specific "Avoid:" line for real failure risks only.
- For multi-reference prompts, name each reference by its order and assign one role, exactly as the reference-image protocol requires.
- Settings line format: `Settings: FLUX 3 | 21:9 | 4k | batch 1`.

### Higgsfield

- Model ids are listed by the Higgsfield `models_list` tool; read `models_get` for valid resolutions and ratios before writing the settings line. Balance and history are readable with `balance` and `show_generations`.
- FLUX 3 at 4K costs 19 credits per image; Nano Banana Pro (`nano_banana_pro`) at 4K costs 4 and Nano Banana 2 costs 3. Failed jobs are not charged. Higgsfield's history labels `nano_banana_pro` jobs as `nano_banana_2`; the different price shows the request was billed as Pro.
- Higgsfield image jobs cannot be cancelled once submitted, so confirm the shot list before batching.
- Do not pass a 4K FLUX 3 result back in as a reference by its job id: those jobs fail within seconds. Download the result, downscale it to about 2560 px on the long edge, upload it with `media_upload` + `media_confirm`, and reference the new media id.
- Character names in prompts may trip moderation; describe the person instead of naming them.
- Only submit a generation when a generation tool is available and the user has asked for it; each run spends credits. If no generation tool is exposed, deliver the prompts and settings ready to paste.
