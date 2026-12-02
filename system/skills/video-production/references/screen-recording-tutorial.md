# Screen-recording tutorials

## Prepare new captures

- Reuse supplied footage when usable. For new captures, record the source
  revision, runtime build, environment and role; confirm the running app's
  navigation and target feature.
- Walk the intended flow. Mark scenes as complete, partial or blocked in the
  script; bound narration to what can actually be demonstrated.
- Use isolated demo data and identified synthetic media.
- If unexpected device input appears, pause capture and coordinate ownership.

## Capture actions and results

- Keep the viewport consistent. Let the UI settle around each action; exclude
  loading openings, debugging overlays and unrelated private content.
- Record the starting state, action and resulting saved/published state.
  Reopen saved content when needed to verify persistence.
- When only a menu is shown, stop the explanation at that menu. Record screenshot
  supplements in the edit manifest instead of presenting them as live actions.

## Edit captures

- If simulator VFR footage seeks to the wrong frames, create a constant-frame-rate
  proxy before cutting. Use the proxy timeline and verify actual cut boundaries;
  keep the original for recovery.
- For silent captures with separate narration, adapt the frame rate and dimensions:

```sh
ffmpeg -i raw.mp4 -vf "fps=30,scale=-2:920,setsar=1" -an -c:v libx264 -crf 20 proxy.mp4
```

- When source audio is needed, retain and synchronize it instead of using `-an`.
- Correct transcription homophones against the script while preserving verified
  speech timing.
- Check menu, save and recovery scenes against their claimed results. Identify
  local demonstrations separately from release or real-device acceptance.
