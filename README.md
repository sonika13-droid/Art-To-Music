# Stroke & Circuit

Stroke & Circuit is a browser-based canvas that turns drawing gestures into live music. Drag to play pitched instruments and tap to add percussion. The demo library has four short performances you can keep, edit, or export.

## Run locally

Serve the repository from a local web server. For example, with Python installed:

```sh
python -m http.server 8000
```

Open http://localhost:8000 and choose **Start drawing** or **Browse demos**. Audio uses the included Tone.js 15.0.4 build and starts after a click or tap. If audio cannot load, you can still draw in silent mode.

## Demos

Open **Browse demos** on the welcome screen or **Demos** above the canvas. Demo soundtracks play independently of the drawing animation, so a dropped animation frame does not interrupt the music. Each performance adds a new piece of artwork when it finishes, and you can undo it in one step.

- **Neon Orbit** pairs glowing loops with pentatonic synth chords.
- **Tidal Signal** draws rolling ribbons over a slower minor-key beat.
- **Solar Bloom** traces colorful petals with bright major-key leads.
- **Pixel Parade** draws stepped melodies over syncopated drums.

## Play the canvas

- **Pitch and stereo:** Higher strokes play higher notes, and left/right position controls stereo pan.
- **Instruments:** Slow, medium, and fast strokes default to bass, keys, and lead. Change the assignments in Mapping. Tap low for kick, in the middle for snare, and high for hi-hat.
- **Brushes:** Choose Solid Pen, Neon Glow, Double Ribbon, Rainbow Cycle, or Sparkle Dust. The eraser is silent.
- **History:** Undo and redo from the toolbar. Use Ctrl/Cmd+Z to undo, or Ctrl/Cmd+Shift+Z to redo. Clear can also be undone.
- **Sessions:** Record a take, stop, then play it back over your drawing. Enable **Loop playback** to repeat it, and draw along while it plays. Use **Stop** or Escape to end playback. Takes live in the current tab and replay with the current instrument mapping, scale, and volume.
- **Export:** Save the current artwork as a PNG. The exported image includes any playback strokes currently visible.

The app uses HTML Canvas, Pointer Events, and Tone.js. There is no build step.
