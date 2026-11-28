# Storyboard Template

Use this template as a starting point; adapt the number of shots and fields to the song rather than forcing a fixed shot count.

## Project header

- Song / artist (only confirmed values):
- Audio duration / source:
- Lyric source and timing granularity (word, phrase, or line):
- BPM / beat-grid confidence and method:
- Output aspect ratio / resolution / fps:
- Visual system / palette / materials:
- Reference-video techniques studied (if applicable):
- Explicitly excluded imitation elements:

## Shot table

| # | Start–end | Lyric cue / section | Narrative purpose | Main action + expression | Shot size / camera | Palette / light | Subtitle motion / placement | Transition out |
|---|---|---|---|---|---|---|---|---|
| 1 | 00:00–00:00 | Intro / cue | Establish place / mood | One readable action and emotion | Wide / medium / close; camera move | Motivate color | Timing evidence, entrance, safe area | Carry an object/action/shape into next shot |

### Shot-planning rules

- Every lyric line or meaningful phrase gets one clear main action, even if several lines share a continuous shot.
- Identify emotional peaks and assign close-ups or medium-close shots with an intentional light/color shift.
- Keep the character in purposeful screen-space motion. Note where the camera follows and where residual actor travel must remain visible.
- Mark title/end cards separately from lyrics so they do not overlap or duplicate.
- Include transitions for every adjacent pair, including intro→first lyric and last lyric→outro.

## Adjacent-shot continuity table

| Pair | Beat/lyric anchor and confidence | Carried action / object / shape | Actor screen position, size, facing, pose phase | Camera continuity | Transition mask / direction | Incoming reveal check |
|---|---|---|---|---|---|---|
| 1→2 | Approximate beat or exact cue; note confidence | e.g. raised hand becomes a paper edge | Explicit normalized screen coordinates or named anchor; keep position/scale/facing continuous | Same continuous transform or motivated reframe without a reset | Foreground paper sweeps left→right; scene changes only while masked | New scene revealed progressively; no pop/teleport |

For each seam, describe three moments: outgoing state, masked overlap, incoming state. If the character itself should change action, put the pose transition under the mask or define a continuous overlap; do not teleport between default pose coordinates.

## Title / end-card plan

| Card | Time | Exact supplied/verified text | Animation phases | Safe area | Relation to lyric/scene |
|---|---|---|---|---|---|
| Intro | | | Enter → settle → hold → exit once | | |
| Outro | | | Enter → settle → hold → fade with music | | |
