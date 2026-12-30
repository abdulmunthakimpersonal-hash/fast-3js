<p align="center"><img src=".claude-plugin/icon.png" width="96" alt=""></p>
<h1 align="center">Fast 3JS</h1>
<p align="center">Your agent turns Three.js projects into videos, on your own computer.</p>
<p align="center"><a href="https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases/latest"><img src=".github/download.svg" width="300" alt="Download for Windows"></a></p>
<p align="center"><sub>Windows 10 or 11, 64-bit. Free. On the page that opens, get the file that ends in <code>setup.exe</code>.</sub></p>

![First it gets to know the computer, then an agent's render runs, and the finished video plays](https://github.com/abdulmunthakimpersonal-hash/fast-3js/raw/media/demo.gif)

<p align="center"><sub>The real app, with the waiting sped up. <a href="https://github.com/abdulmunthakimpersonal-hash/fast-3js/blob/media/demo.mp4">Watch it as a video</a></sub></p>

Ask Claude, Codex, Cursor or another agent for a video of your Three.js project. It looks at a few frames, tells you how long it will take, and renders it with Fast 3JS. You watch it happen in the app, in a browser tab or right in the chat.

- **Your agent has the brain, the app has the muscle.** The app has no render button. It renders what your agent asks for and keeps every finished video in one place.
- **Every frame is exact.** The page's clock is stopped and moved one frame at a time, so the video is smooth however slow the computer is.
- **Three qualities.** *Fast* for a quick look, *Standard* for most videos, *Max* for the final one.
- **Every size keeps your shape.** 3:4 stays 3:4, from 720p to 4K. Nothing is stretched.
- **With voice, music and effects.** Your agent makes or picks the sounds; Fast 3JS puts them in at the right moment and balances them. Change them later without rendering again.
- **Nothing is lost.** Stop a render, close the app or restart the computer: your agent can carry on where it stopped.
- **Fast 3JS uploads nothing.** No account, no server, no cloud.

## The first start

1. Get the setup program from [the latest release](https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases/latest) and open it.
2. Windows does not know the maker of this program yet, so it warns you. Choose *More info*, then *Run anyway*. `SHA256SUMS.txt` on the release page lets you check that your file is the real one.
3. Fast 3JS gets what your PC does not have yet, by itself:
   - **ffmpeg, 37 MB,** only if your PC has none. It makes the video file.
   - **Chrome for Testing, 218 MB,** only if there is no Chrome, Edge or Brave. It draws the frames, hidden.
4. It tests your graphics chip and video encoders for up to half a minute, and keeps what is quickest.

Both downloads come from their makers' pages, are checked before they are used, and stay private copies for Fast 3JS.

**Your PC needs a graphics chip.** Any normal PC or laptop has one, also without a separate graphics card. Virtual machines and servers often do not; Fast 3JS may still start there, but it is very slow and not supported.

Development for Linux and the Mac is paused.

## Connect your agent

The easiest way is to give your agent this line. It follows [AGENTS.md](AGENTS.md), the full guide for setting up and rendering:

> Set up https://github.com/abdulmunthakimpersonal-hash/fast-3js for me

Or do it yourself. In Claude Code, run this once in PowerShell:

```powershell
claude mcp add fast-3js --scope user -- "$env:LOCALAPPDATA\Fast 3JS\dist\node.exe" "$env:LOCALAPPDATA\Fast 3JS\dist\mcp.mjs"
```

In the Claude desktop app, open `fast-3js.mcpb` from [the latest release](https://github.com/abdulmunthakimpersonal-hash/fast-3js/releases/latest).

Codex, Cursor, VS Code, Gemini CLI and others, also without the app: [docs/connect.md](docs/connect.md).

Then start a new session in your project and ask:

> Render this to a 12 second vertical video

## The home page

Every render shows up here, live, with the agent that started it. It is the same page in the app, in your browser at http://127.0.0.1:23357 while your agent uses Fast 3JS, and in the chat of agents that can show pages, such as Claude.

![The home page: one render in progress, and finished videos below it](https://github.com/abdulmunthakimpersonal-hash/fast-3js/raw/media/home.png)

Quality, size, frames a second and bitrate: set them once on the settings page, and every video uses them.

## What it can render

| Project | |
|---|---|
| A folder with an `index.html` | Works as it is |
| A Vite project, including React Three Fiber | After `npm install`. It is built into a private folder; your files stay untouched. Building runs the project's own code, so your agent asks you once per folder |
| Other build tools | After their build |
| A web address, such as your dev server | Works as it is |
| WebGL 1, WebGL 2 and 2D canvases | Yes. WebGPU has not been tested yet |

Videos come out as MP4 or ProRes with sound, or as a small GIF.

## What to expect

**Only one canvas is recorded.** It is the largest WebGL one, or the largest 2D one if there is none. HTML on top of it is not in the video. `<video>` textures and movement that follows playing music do not come out right.

**It cannot make your graphics chip faster.** It only wastes very little of its time. Other heavy programs share the same chip, so closing them helps. A real graphics card helps a lot.

**The quality of the scene is yours.** *Max* shows your project at its best. It does not add detail that is not there.

These are measurements from one laptop with a small processor (Intel i5-1155G7) and no graphics card, with other programs open:

| 1080 × 1440, 48 frames a second | Fast | Standard | Max |
|---|---|---|---|
| One minute of a lighter film | about 5 min | about 6 min | about 12 min |
| One minute of a heavy film | about 7 min | about 12 min | about 22 min |

Each number is the middle one of several short runs. While somebody works on the computer it takes longer: three whole films of about two minutes took 30, 43 and 53 minutes in *Standard*. An ordinary page is much quicker: 17 seconds at 1080 × 1920 and 60 frames a second took about 2 minutes in *Max*.

And this is what a second render costs after a change. Films in the [film layout](docs/films.md) take over every part that still looks the same from the last video:

| A film of 15 seconds | Time |
|---|---|
| The first render | 82 s |
| Again, with nothing changed | 1 s |

Your agent measures your own project before it starts and tells you the time.

## Privacy

Fast 3JS works on your PC and only listens there, on `127.0.0.1`. It has no account, no statistics and no advertising. It goes online for two things:

| When | Where |
|---|---|
| It looks for a new version: every time the app or your agent opens it | GitHub |
| It gets ffmpeg or Chrome for Testing, if your PC has none | GitHub and Google |

They see what any website sees, such as your internet address, but nothing about your projects or videos.

**Your agent does see pictures.** It looks at a few frames before a render and at nine pictures of the finished video. If your agent works in the cloud, such as Claude or Codex, those pictures go to its maker like everything else in your chat. The video itself does not.

Your project is still a web page: its own code can use the internet, as in any browser. The window uses WebView2 by Microsoft, which belongs to Windows. If your PC does not have it, the setup program gets it from Microsoft.

## Updates

Fast 3JS updates itself. Every time the app or your agent opens it, it looks for a new version, checks its signature and uses it. It never does that in the middle of a render. Your videos and settings stay.

To turn updates off, run this in PowerShell, then close Fast 3JS and your agent and open them again. To turn them back on, run it with `on` instead of `off`.

```powershell
setx FAST3JS_UPDATES off
```

## Remove it

Windows Settings, Apps, Fast 3JS, Uninstall. Your finished videos always stay, in `Videos\Fast 3JS` or the folder you chose. Tick the box for app data to delete the list of renders and your settings as well.

If you connected Claude Code with the line above, remove that too: `claude mcp remove fast-3js --scope user`.

## Something is wrong?

[Tell us about it](https://github.com/abdulmunthakimpersonal-hash/fast-3js/issues). Everybody can read what you write there, so leave out private pictures and folder names.

## License

**All rights reserved.** You may install and run Fast 3JS for free, and the videos you make with it are yours, also for commercial use. You may not copy, change, share, sell, port or reverse engineer it, or use its code or design to make something else, with or without AI. The [LICENSE](LICENSE) has the exact terms.

It contains packages by others, which keep their own licenses: [dist/app/LICENSES.txt](dist/app/LICENSES.txt).
