# MAKE MUSIC — Pattern Studio

A browser-based music pattern editor. Write notes as JSON, play them with a Web Audio synthesizer, and transform the same composition with tempo, transposition, note-length, scale-filter, waveform and volume controls.

## Use it

1. Open the GitHub Pages site after Pages has been enabled.
2. Press **Load example** and **Play**, or edit the JSON pattern.
3. Change the controls to hear different versions of the same pattern.
4. Use **Export pattern** to save your composition as JSON, or **Import file** to load one.

## Pattern format

```json
{
  "title": "My tune",
  "bpm": 110,
  "notes": [
    { "pitch": "C4", "start": 0, "length": 1, "velocity": 0.8 },
    { "pitch": "E4", "start": 1, "length": 1, "velocity": 0.7 },
    { "pitch": "G4", "start": 2, "length": 2, "velocity": 0.9 }
  ]
}
```

- `pitch`: note name and octave (for example, `F#4`).
- `start`: when the note begins, measured in beats.
- `length`: duration measured in beats.
- `velocity`: relative loudness from 0 to 1.

The current version synthesizes note patterns in the browser. It does not yet convert arbitrary audio recordings or commercial song files into note data. Audio is generated locally and is not uploaded.

## Publish with GitHub Pages

In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

The site URL will be: https://aneeshsinha82-design.github.io/make-music-/
