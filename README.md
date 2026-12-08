# Read-Aloud Maths — multilingual demo

A single scrollable page in Arabic, Polish and English where the mathematics gets harder as you go down. Narration is generated live by the browser's speech engine plus MathCAT, so there is no recorded audio file.

## Run it

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. A plain static server is enough; the player bundle is loaded from the Railway deployment.

## Host it

The page is three static files, so any static host works. On GitHub Pages: **Settings → Pages → Source: GitHub Actions**, then add `.github/workflows/pages.yml` that uploads the repository root as the artifact. On Netlify or Railway, publish the repository root with no build command.

The only requirement is that the host serves the page over HTTPS, because the player bundle is fetched from an HTTPS origin.

## How it works

The page contains one `<math-read-aloud-player>` element wrapping three `<section>` blocks:

```html
<math-read-aloud-player narration="tts" lang="en" marked-stream-src="stream.json">
    <section id="arabic" lang="ar">…</section>
    <section id="polish" lang="pl">…</section>
    <section id="english" lang="en">…</section>
</math-read-aloud-player>
```

- `narration="tts"` speaks every segment instead of playing an audio track.
- `lang="en"` sets the language of the player controls.
- Each section carries its own `lang`, so the speech engine picks an Arabic, Polish or English voice per block, and MathCAT switches rule language per equation.
- `stream.json` lists every block by `id` in reading order.

## Difficulty progression

| Language | Blocks | Mathematics |
| --- | --- | --- |
| Arabic | `ar-add`, `ar-linear` | Addition, then a one-step linear equation |
| Polish | `pl-linear`, `pl-system` | Two-step linear equation, then a 2×2 system |
| English | `en-quadratic`, `en-matrix`, `en-integral` | Quadratic formula, 2×2 determinant, definite integral |

## Adding a block

1. Give the element an `id` in `index.html`.
2. Add a matching entry to `stream.json` with `type` set to `text` or `math`.
3. Keep the entries in reading order.

Timestamps are still required by the stream format, but in `narration="tts"` mode they are only used for ordering and for the progress indicator.

## Controls

Play/pause with the button or Space, move between blocks with the arrow keys, click any block to hear it from there, and use the settings panel to change voice, speed, verbosity, rule set, pause length and reading mode.
