<p align="center"><img src=".claude-plugin/icon.png" width="96" alt=""></p>
<h1 align="center">Fast 3JS</h1>
<p align="center">Your agent turns Three.js projects into videos, on your own computer.<br>You get a home page where all of them show up.</p>

![First it gets to know the computer, then an agent's render runs, and the finished video plays](https://github.com/abdulmunthakimpersonal-hash/fast-3js/raw/media/demo.gif)

<p align="center"><sub>The real app, with the waiting sped up. <a href="https://github.com/abdulmunthakimpersonal-hash/fast-3js/blob/media/demo.mp4">Watch it as a video</a></sub></p>

Ask Claude, Codex, Cursor or another agent for a video of your Three.js project. It looks at a few frames, tells you how long it will take, and renders it with Fast 3JS. You watch it happen in the app, in a browser tab or right in the chat.

- **Your agent has the brain, the app has the muscle.** The app has no render button. It renders what your agent asks for and keeps every finished video in one place.
- **With voice, music and effects.** Your agent makes or picks the sounds; Fast 3JS puts them in at the right moment and balances them. Change the voice later without rendering again.
- **Your settings.** Quality, size up to 4K, frames a second and bitrate: set them once in the app, and every video uses them.
- **Every frame is exact.** The page's clock is stopped and moved one frame at a time, so the video is smooth however slow the computer is.
- **It tunes itself.** The first time, it tests your computer's graphics and video encoders and keeps what is quickest.
- **Fast 3JS uploads nothing.** No account, no server, no cloud. It only listens on your own computer, and only asks GitHub for its newest version. Your project is still a web page: its own code can use the internet, as in any browser.
- **It stays up to date.** Every time it opens, it looks for a newer version, checks that it is the real one, and uses it: in the app and for your agents alike, and never in the middle of a render.
- **Nothing is lost.** Stop a render, close the app or restart the computer: your agent can carry on where it stopped.

## Set it up

**For Windows and Linux.** Development for the Mac is paused.

Give your agent this:

> Set up https://github.com/abdulmunthakimpersonal-hash/fast-3js for me

It follows [AGENTS.md](AGENTS.md), the full guide for setting up and rendering. In Claude Code you can also do it yourself:

```
claude plugin marketplace add abdulmunthakimpersonal-hash/fast-3js
claude plugin install fast-3js@fast-3js
```

Every other agent: [docs/connect.md](docs/connect.md).

**On Windows** you can also start with the [setup program](https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases/latest), and need nothing else: it brings Node.js, and when it opens it gets ffmpeg if you do not have it, and Chrome for Testing if there is no Chrome, Edge or Brave. Both come from their makers' pages, are checked, and are private copies in `.fast-3js` in your user folder. Then give your agent the line above.

Then start a new session in your project and ask:

> Render this to a 12 second vertical video

Without the setup program you need [Node.js](https://nodejs.org) 22 or newer, [git](https://git-scm.com), [ffmpeg](https://ffmpeg.org) and a browser such as Chrome, Edge or Brave. Your agent checks this for you.

**Your computer needs a graphics chip.** Any normal PC or laptop has one, also without a separate graphics card. Virtual machines and servers often do not; Fast 3JS may still start there, but it is very slow and not supported.

## The home page

- **The app**, with a setup program for [Windows and Linux](https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases/latest). It is not signed yet, so your system warns you the first time: on Windows choose *More info*, then *Run anyway*.
- **In a browser:** http://127.0.0.1:23357, whenever your agent is using Fast 3JS.
- **In the chat**, for agents that can show pages, such as Claude.

They all show the same thing, live, and say which agent is connected.

![The home page: one render in progress, and finished videos below it](https://github.com/abdulmunthakimpersonal-hash/fast-3js/raw/media/home.png)

## What it can render

| Project | |
|---|---|
| A folder with an `index.html` | Works as it is |
| A Vite project, including React Three Fiber | After `npm install`. It is built into a private folder; your files stay untouched. Building runs the project's own code, so your agent asks you once per folder |
| Other build tools | After their build |
| A web address, such as your dev server | Works as it is |
| WebGL 1, WebGL 2 and 2D canvases | Yes. WebGPU has not been tested yet |

It records one canvas: the largest WebGL one, or the largest 2D one if there is none. HTML on top of it, `<video>` textures and movement that follows playing music are not recorded correctly. Videos come out as MP4 or ProRes with sound, or as a small GIF.

**Fast** is quickest and a little softer. **Standard** is close to Max in much less time. **Max** is the best quality Fast 3JS makes: full size, full detail, for your final video.

## How fast is it?

It cannot make your graphics chip faster, but it wastes very little of its time. It uses the quickest graphics path your computer has, converts colours on the graphics chip, and never paints the hidden page.

Measured on a laptop without a graphics card (Intel Iris Xe): a detailed film of 2 minutes 15 seconds, 1080 × 1440 at 48 frames a second, took 15 minutes in Fast. Simple scenes take seconds. A real graphics card helps a lot.

Projects in the [film layout](docs/films.md) gain the most.

## License

**All rights reserved.** You may install and run Fast 3JS for free, and the videos you make with it are yours, also for commercial use. You may not copy, change, share, sell, port or reverse engineer it, or use its code or design to make something else, with or without AI. The [LICENSE](LICENSE) has the exact terms.

It contains packages by others, which keep their own licenses: [dist/app/LICENSES.txt](dist/app/LICENSES.txt).
