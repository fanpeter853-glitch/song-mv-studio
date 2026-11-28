# Song MV QA Checklist

## Before preview

- [ ] Confirmed input audio, song length, source start offset, and target specs.
- [ ] Verified lyrics and timing source; marked line-level timing as line-level.
- [ ] Confirmed beat-grid uncertainty / half-time alternatives rather than treating estimates as facts.
- [ ] Storyboard has one principal action per lyric phrase and all adjacent-shot transitions documented.
- [ ] Title / artist strings are supplied or verified; no guessed credits or dates.

## Acting and composition

- [ ] Character root travels visibly through the frame where planned; camera follow does not cancel all motion.
- [ ] Feet/ground contact, weight shift, torso, head, arms, props, and clothing motion read as a coherent action.
- [ ] Required emotional expressions are legible in the selected shot size and orientation.
- [ ] Every lyric line/phrase has an intentional main action; no unexplained held default pose.
- [ ] Emotional peaks have suitable close/medium-close framing and motivated lighting/color changes.
- [ ] Shot sizes are not accidentally all wide or all close; subtitles do not cover face/hands/story-critical props.

## Subtitle and titles

- [ ] Exact lyric text checked against authorized source; no substitutions or invented words.
- [ ] Animation timing honestly reflects source precision; line timing is not represented as verified word timing.
- [ ] Text is readable at target display size, within safe margins, with adequate contrast.
- [ ] Intro and outro cards enter, settle, hold, and exit once; no repeated oscillation or duplicate re-entry.
- [ ] Song title and artist are correctly spelled and legible.

## Transitions — inspect before/during/after each seam

- [ ] Transition starts on a stated beat/lyric anchor with confidence noted.
- [ ] Action, object, shape, direction, or eyeline carries across the cut.
- [ ] Actor position, scale, facing, and motion phase remain continuous or are intentionally masked.
- [ ] Camera transforms do not reset at the seam.
- [ ] Mask/wipe moves continuously; it does not pause as a full-screen sheet unless a deliberate paper-card beat is storyboarded.
- [ ] No one-frame scene pop, character teleport, sudden disappearance, or background object popping due to camera move.
- [ ] No unmotivated hard cut, full-screen dissolve, random shake, or repetitive push-pull.

## Motion diagnostic

- [ ] Extracted frames at 0.5 s / 2 fps and computed adjacent-frame differences.
- [ ] Logged threshold, resolution, median/mean difference, near-static spans and longest span.
- [ ] Treated metrics as triage only; reviewed all flagged ranges visually and checked actor bounding-box movement.
- [ ] Purposeful still moments are narratively motivated, brief enough, and not confused with renderer stalls.
- [ ] Compared flagged ranges before/after targeted edits using identical sampling settings.

## Final media

- [ ] Full render completed at approved resolution/fps/duration; final is not a preview or diagnostic proxy.
- [ ] Original song muxed from the intended offset; no unintended silence, drift, clipping, or truncated ending.
- [ ] Probe confirms expected video/audio codecs, dimensions, frame rate, stream start times, stream durations, sample rate, and channel count.
- [ ] Full-file decode completed successfully.
- [ ] Spot-checked intro/title, representative lyric/cut points, emotional peaks, and outro/end fade.
- [ ] Delivered actual MP4, self-contained HTML preview, storyboard, and analysis/QA notes; clearly listed any outstanding issues.
