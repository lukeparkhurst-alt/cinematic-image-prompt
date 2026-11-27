# cinematic-image-prompt

A Claude skill for writing cinematic still-image prompts. It turns a brief, script, storyboard or reference into paste-ready prompts for FLUX 3, Nano Banana 2, Nano Banana Pro and GPT Image 2, written the way a cinematographer would direct and photograph the frame.

It covers characters, environments, architecture, storyboard frames and reference sheets. For moving images, use the companion skill, [cinematic-video-prompt](https://github.com/lukeparkhurst-alt/cinematic-video-prompt).

## The principle

Every sentence in a prompt should be able to change visible pixels. The skill translates narrative intent into observable evidence inside one frozen frame: a camera position, a lens, a light source, a material and a decisive instant, rather than a list of adjectives.

## What it does

1. Reads the brief and settles the frame's one job, the model, aspect ratio and resolution. It asks at most three questions, and only when the answer would change the image.
2. Builds a continuity bible for any recurring character, costume, prop or location, so that every prompt in a set stands on its own.
3. Runs a composition pass: attention order, screen map, camera position before lens, one compositional structure, depth planes, light and focus hierarchy, and an edge-and-tangent scan.
4. Chooses one coherent capture system: camera body, format, lens family, focal length, T-stop and shutter character, each with a visible reason.
5. For architecture, works through site, concept, massing, structure, envelope, materials, joints and weathering, and describes materials as systems rather than colours.
6. Checks the prompt against a silent preflight, then returns one paste-ready prompt per shot with a separate settings line.

## Contents

| File | Covers |
|---|---|
| `SKILL.md` | Entry point: workflow, reference sheets, model notes |
| `references/01_master_cinematic.md` | Model routing, resolutions, brief interpretation, constraint hierarchy, reference-image protocol, decisive instant, motion in a still, lens logic, lighting, grade, exact text, edits, sequences, prompt architecture, camera and lens vocabulary, preflight |
| `references/02_composition.md` | Frame job, attention order, aspect-ratio strategy, shot sizes and crops, camera coordinates, compositional structures, depth planes, blocking, tangents, reflections, sequence continuity |
| `references/03_architectural_design.md` | The architectural chain, practice-informed design logic, constructability, architectural camera and lens, material systems from concrete to ETFE, light that reveals architecture, weathering, people |

## Install

**Claude Code**

```bash
git clone https://github.com/lukeparkhurst-alt/cinematic-image-prompt ~/.claude/skills/cinematic-image-prompt
```

On Windows the folder is `%USERPROFILE%\.claude\skills\`. To install it for one project only, clone it into that project's `.claude/skills/` folder instead.

Claude uses the skill when you ask for image prompts, or you can call it directly:

```
/cinematic-image-prompt a dusk hero still of the pavilion from the lake --model nbpro --res 4k
```

**Claude apps**

Download the repository as a ZIP (Code, then Download ZIP) and upload it under Skills in Claude's settings.

**Other models and tools**

The files are plain Markdown. `SKILL.md` and the three reference files work as a system prompt or knowledge base with any capable language model.

## Example requests

- "Three storyboard frames for a night arrival at a ferry terminal in the rain, 21:9, Nano Banana Pro."
- "A character turnaround for the lighthouse keeper: front, three-quarter, profile and back."
- "A hero still from this render at golden hour. Keep the geometry; change the light and atmosphere."
- "An environment reference plate for a timber boathouse on a Norwegian fjord, plus a material detail plate."

## Models

Written for FLUX 3, Nano Banana 2, Nano Banana Pro and GPT Image 2, with notes for running them through Higgsfield. Model names, limits and prices change often, so check anything specific against the provider's own documentation before relying on it.

## Licence

MIT. See [LICENSE](LICENSE).

## About

Made by [Afterform Studio](https://www.afterform.co.uk), an architect-led studio working across architecture, visualisation, film and AI. The release is described on [AF_LAB](https://www.afterform.co.uk/af-lab/cinematic-prompt-skills/).
