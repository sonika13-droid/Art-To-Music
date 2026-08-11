# Stroke & Circuit — Sonic Canvas

**Stroke & Circuit** is an interactive, multi-touch digital art and music workspace built directly on the web. It translates gestural drawing strokes on a canvas into synthesized music in real time, bridging the gap between digital painting and sound generation. By tracking brush coordinates, speeds, and pressure vectors, it dynamically generates chords, melodic leads, driving bass lines, and rhythmic beats.

---

## Key Features

### 🎨 Visual & Creative Controls
*   **HSL Color Wheel**: A custom-drawn circular color canvas picker supporting continuous hue and saturation selection.
*   **Five Premium Brush Styles**:
    *   `✏️ Solid Pen`: A crisp, classic digital drawing line.
    *   `✨ Neon Glow`: Draws a thin white core with a thick, glowing shadow aura of the active color, producing a realistic glowing neon light effect.
    *   `🎀 Double Ribbon`: Evaluates perpendicular offset vectors to draw two parallel lines running along the brush path.
    *   `🌈 Rainbow Cycle`: Cycles through HSL hues in real time along the segment path.
    *   `⭐ Sparkle Dust`: Renders spaced, glowing particles along the path.
*   **Visual FX Loop**: A high-performance particle generator drawing trails and glowing ripples that expand and fade in sync with note triggers.

### 🎹 Advanced Sound Synthesis (powered by Tone.js)
*   **Keys (Chord Synth)**: A polyphonic FM synthesizer configured with a warm, piano-like tone. Triggers chords and melodies at a medium drawing pace.
*   **Lead (Melody Synth)**: A polyphonic triangle-wave synthesizer with a chorus effect, producing smooth pluck/lead tones at fast drawing speeds.
*   **Bass (Sub Synth)**: A deep, resonant mono-to-poly bass synthesizer that triggers sub-notes on slow, deliberate gestures.
*   **Percussion (Drums)**: Click/tap events on the canvas act as drum pads, triggering a heavy kick synth, clean pitch-swept snare synth, or metallic hi-hat synth depending on the vertical touch quadrant.

### 🎛️ Mapping & Mixer Customization
*   **Instrument Speed Mapping**: Assign any speed tier (Slow, Medium, or Fast) to any synthesizer (Bass, Keys, or Lead) in the left panel.
*   **Real-time Mixer Panel**: "The Band" mixer panel on the right allows adjusting individual instrument volumes, muting, and panning. Its speed range indicators update automatically as you change mappings.

### ⏱️ Performance & Sound Optimizations
*   **Time-based Throttling**: Restricts instrument triggers to a musical cadence (120ms to 200ms) while preserving canvas brush coordinate drawing resolution.
*   **Master Audio Limiter**: Master output passes through a `Tone.Limiter(-1)` to protect speakers against digital clipping.
*   **Ramped Panning Glides**: Panning coordinates glide smoothly using `.rampTo` instead of instant value jumps to prevent click/static transients.
*   **High voice-pool headroom**: Synthesis voice pool supports up to `64` voices to handle high-density note generation during jam sessions.

### ⏺️ Record & Playback Jam-Along
*   **Automated Replay**: Capture drawings and replay them exactly as they were drawn.
*   **Jam-along Playback**: Playback runs in the background on an isolated virtual pointer, allowing users to draw and jam along with their recorded loops simultaneously.

---

## Technologies Used
*   **Tone.js** (v14.7.58) — For Web Audio API scheduling, synthesis, limiting, panning, and chorus effects.
*   **HTML5 Canvas** — Independent drawing and visual effects layers.
*   **Vanilla JavaScript** — State management, math vector calculations (perpendicular offsets, speed averages), and multi-touch listener tracking (`changedTouches`).
*   **Vanilla CSS** — CSS Grid layout, dark mode aesthetic, and custom UI panels.

---

## How to Run Locally

Since the application utilizes Web Audio API and fetches Tone.js via CDN, it must be hosted on a local web server.

1.  **Launch a Local Server**:
    Using `npx` and `http-server`:
    ```bash
    npx http-server -p 8000
    ```
2.  **Access the Application**:
    Open your browser and navigate to:
    ```
    http://localhost:8000/
    ```
3.  **Start Creating**:
    Click the **▶ START AUDIO** overlay, select your brush style/color, and draw to begin generating music!
