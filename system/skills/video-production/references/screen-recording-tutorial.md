# Screen-recording tutorials

Use for videos teaching software operations through actual screen capture.
Apply only the requested stages; do not require a fresh recording when the user
has supplied usable footage.

## Establish what can be demonstrated

- Freeze the relevant release/source revision, runtime build, role and demo
  environment. A simulator's name or a Git checkout alone does not identify the
  running app. Confirm its navigation and target feature; if the baseline
  changes, check the affected scenes rather than restarting unrelated work.
- Walk through the intended workflow before finalizing its script. Mark each
  feature as demonstrable end to end, demonstrable to a specific boundary, or
  unavailable. Explain that boundary; do not narrate an unrecorded successful
  save, publication or notification.
- Prefer isolated demo data and identified synthetic media. Preserve the user's
  accounts, existing app data and permissions. Recording work does not itself
  authorize product fixes, deployments, credential creation or database changes;
  necessary setup follows existing project authorization.
- Check whether another person or process controls the device. Coordinate
  ownership when unexpected input appears instead of fighting for focus.

## Script and capture

- Organize around the viewer's task and role. Introduce the starting state,
  demonstrate the meaningful action, then show its result. Budget chapters to
  the agreed total duration; do not impose a universal video length.
- Capture readable UI at a consistent viewport and hide unrelated private
  content. Record sections with a short settle before and after actions. Avoid
  loading screens as openings and debugging overlays in takes.
- For save/publish claims, capture the result, reopening it when useful. A button
  click or request acknowledgement alone may not prove the outcome.
- Stills can explain a missed picker state or summarize a secondary screen.
  Identify them in the edit record; do not turn them into apparent live
  interactions. A menu-only demonstration remains a menu-only claim.

## Edit with reliable timing

Some simulator recordings have sparse variable frame timestamps. Fast input
seeking can land on misleading frames even when contact-sheet thumbnails look
plausible. When this occurs, first make a constant-frame-rate editing proxy and
use its timeline for cuts. Preserve the original for recovery.

For example, adapt frame rate and dimensions to the production:

```sh
ffmpeg -i raw.mp4 -vf "fps=30,scale=-2:920,setsar=1" -an -c:v libx264 -crf 20 proxy.mp4
```

This example drops audio: use it only for silent captures with separate
narration. Retain and synchronize source audio when needed. Recheck actual cut
boundaries; a contact-sheet cell is not an exact timestamp.

- Match narration to visible actions and allow time to understand the result.
  Trim idle waits without cutting the evidence of completion.
- Align subtitles to final narration. Correct provider transcription homophones
  against the script while preserving verified speech timing.
- Review rendered openings, menu states, saves, recovery examples and endings.
  Separate local demonstration evidence from release or real-device acceptance;
  do not claim delivery to recipients or notifications from a local saved draft.
