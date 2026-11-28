# Song MV Studio — portable Agent Skill

This folder contains a portable, tool-agnostic skill specification for creating original music videos from user-provided audio. It is intended to be adapted for compatible agent systems such as Codex, Doubao agents, or other assistants that support reusable skill instructions.

## Contents

- `SKILL.md` — workflow, defaults, tool-adaptation rules, and delivery gates.
- `references/storyboard-template.md` — shot and transition-continuity template.
- `references/qa-checklist.md` — preview, animation, transition, audio, and final-delivery checks.
- `evals/evals.json` — four realistic test prompts and expected behaviors.

## Included defaults

- Audio is required; lyrics/timing files and reference videos are optional.
- Code-drawn visuals by default; no AI image/video generation unless the user changes that preference.
- Learn general techniques from reference videos without copying exact frames, characters, layouts, or distinctive shot sequences.
- Default format is landscape 16:9, 1920×1080, 30 fps.
- Preview before high-cost final render; require explicit approval unless already authorized.
- Final requested deliverables: MP4, self-contained HTML preview, storyboard, and analysis/QA notes.
- Be explicit about unavailable tools and use only capabilities present in the target Agent's environment.

## Portability

This is an instruction bundle, not a self-contained renderer. Codex, Doubao, or another Agent must have access to suitable file handling and media tools to execute each stage. The skill explicitly instructs the Agent to probe its tools and adapt rather than assume FFmpeg, Python libraries, a browser, or a particular plugin exists.

The bundle has not been imported or tested inside Codex or Doubao. Their exact installation procedure depends on the version and skill mechanism enabled in those products. Load `SKILL.md` as the skill entry file (or adapt it to the target's skill schema) and retain the relative `references/` and `evals/` directories.
