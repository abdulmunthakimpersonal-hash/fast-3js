# The film layout

Any page works with Fast 3JS. A project in this layout can do more: jump to any moment at once, and let the quality setting decide how many passes each frame gets for soft shadows, depth of field and motion blur.

```
my-film/
  package.json          with esbuild and three installed
  public/index.html     a canvas, and <script type="module" src="app.js">
  public/...            models, textures
  src/main.ts
  src/world.ts
  src/story.ts
  out/final_audio.wav   optional sound
```

Fast 3JS bundles `src/main.ts` in memory and never changes your files. It looks for these names:

| File | Name | What it is |
|---|---|---|
| `story.ts` | `export const END` | Length in seconds, written as a plain number |
| | `apply(t)` | Puts the whole world in its state at `t` seconds. Returns the camera shot, with `ap` as the lens opening |
| `world.ts` | `render(t, passes, shutter, apply)` | Draws one finished frame as the average of `passes` drawings, spread over `shutter` seconds around `t` |
| | `size(w, h)` | Sets the size of the picture |
| | `R`, `scene`, `sun`, `dome` | The renderer, the scene, and the two lights with shadows |
| `main.ts` | imports `render`, `size`, `R` and `apply` | |
| | `passes(t, fps, base)` | How many passes frame `t` needs: `base`, plus extra on fast camera moves |
| | `window.ready = true` | Set when everything is loaded. Set it to a text to report an error |

Films are 1080 × 1440 at 47.952 frames a second unless a `fast3js.json` next to `package.json` says otherwise:

```json
{ "title": "My film", "width": 1920, "height": 1080, "fps": 24 }
```

The size belongs to the film, so `start_render` does not take one.

**Max** uses 12 passes with your own shadow settings. **Standard** uses 6 and **Fast** 4, with shadows shared between passes.

## A small example

`src/story.ts`

```ts
export const END = 6;
export const apply = (t: number) => { ball.position.y = Math.abs(Math.sin(t * 3)); return { ap: 0 }; };
```

`src/world.ts`

```ts
export const size = (w: number, h: number) => { R.setSize(w, h, false); camera.aspect = w / h; camera.updateProjectionMatrix(); };
export function render(t: number, passes: number, shutter: number, apply: (t: number) => any) {
  for (let i = 0; i < passes; i++) { apply(t + ((i + 0.5) / passes - 0.5) * shutter); addToAverage(scene, camera, 1 / passes); }
  showAverage();
}
```

`src/main.ts`

```ts
import { render, size, R } from './world';
import { apply } from './story';
const passes = (t: number, fps: number, base: number) => base;
await loadEverything();
size(540, 720); render(0, 4, 0, apply);
(window as any).ready = true;
```
