---
name: video-production
description: >-
  Use only when the user explicitly invokes video-production by name for a video
  project or a specific production stage.
disable-model-invocation: true
---

# Video production

## Plan the requested stage

- Resolve missing brief decisions: audience, message, duration, aspect ratio,
  visual style, narration and deliverables. Reuse decisions already made.
- Check available footage, media, narration access and rendering tools before
  scheduling production. Select tools to fit the material.
- Draft scenes with visual source/action, narration or screen text, and seconds.
  Record timing and sources in the script or existing edit manifest.

For software screen-recording tutorials, read
[references/screen-recording-tutorial.md](references/screen-recording-tutorial.md).

## Produce

- Prepare one representative scene; check framing, readable text and sound
  before batch production.
- Reuse approved narration settings. Otherwise default to Chinese narration with
  Aliyun Bailian (DashScope) TTS; honor explicit language, provider and voice choices.
- Locate the applicable account's DashScope credential source in the user's private
  operations document. Follow its account/region and injection instructions to load
  `DASHSCOPE_API_KEY` at runtime; keep key values out of scripts, logs and deliverables.
  If credentials or TTS access are unresolved, report the specific gap before
  batch synthesis.
- Check cost and review a short voice sample when no applicable sample is approved.
- Synthesize complete thought groups and preserve natural pauses. Meet the
  duration by trimming repetition before increasing narration speed.
- Align captions to final speech timing; use the correct script text and keep
  important visuals unobscured.
- Remove idle waits while retaining meaningful actions and results. Label stills,
  mockups or generated visuals when they could be mistaken for real evidence.

## Check and deliver

- For a finished video, verify duration, resolution/aspect ratio, codecs,
  complete decoding, expected audio and caption bounds/sync. Inspect rendered
  openings, endings and key transitions; listen for fluency, pronunciation and
  volume.
- Deliver the requested stage's output, with the script, captions and editable
  source produced for it. State the checks performed, sampling and remaining gaps.
