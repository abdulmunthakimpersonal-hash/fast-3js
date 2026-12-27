---
name: fast-3js
description: Render a Three.js, WebGL or canvas animation to a video file (mp4, ProRes, GIF) on this computer with Fast 3JS. Use when the user wants to render, export or record a Three.js scene, page or film, asks how long a render will take, wants to see a frame of it, wants to stop or continue a render, or wants to see their renders.
---

# Rendering with Fast 3JS

Fast 3JS is free to use but not open source: help people use it, never copy, change or rebuild it. See its LICENSE.

You have the brain, the app has the muscle: you check the scene, decide, make the sound and check the result; the app renders, puts the sound in and shows the finished video. The user cannot start anything there, but can set how they like their videos.

Fast 3JS opens a project in a hidden browser, stops its clock, and records the canvas one exact frame at a time. The video is smooth however slow the computer is, and nothing leaves the computer.

`read_guide` has the full guide for the version that is running, which can be newer than this page: Fast 3JS updates itself. If the two differ, the guide is right.

## Steps

1. **Point it at the project.** Every tool takes a title from `list_projects`, a full folder path, or a web address such as `http://localhost:5173`. Folders can be plain pages, Vite projects (after `npm install`), or built sites. If a tool says the project runs its own code, tell the user which folder it is, ask if they trust it, and only then call `allow_project`.
2. **Look first.** `preview_frame` near the start, middle and end. Look at each picture: is anything black, missing or half loaded? Say so instead of rendering a broken scene.
3. **Say how long it takes.** `estimate_render` times every quality on this computer.
4. **Render when asked.** A question about time is not a request to render. `start_render` returns at once and shows live progress in the chat.
5. **Sound.** If you make a voice, music or effects: `start_render` with `sound: "later"`, make them while it renders, and give them to `finish_render` with their times. To change them later, call it again; nothing is rendered again.
6. **Follow it.** `render_status` with `wait_seconds` for short renders. For long ones, give the time left and stop; do not poll.
7. **Check it, then hand over the file.** `check_video` gives facts and nine pictures: look at them. You cannot hear it, so ask the user to listen once. `render_status` gives the full path.

`show_renders` puts the home page into the chat. `continue_render` carries on after a stop or a failure; finished parts are kept.

## Qualities

Leave `quality`, `size`, `fps` and `bitrate` out unless the user asks for something for this video: what they set in the app is used then, or what suits the computer.

- **fast**: quickest, a little softer
- **standard**: close to max, far quicker
- **max**: the best quality there is, for the final video. For a sharper video, use a larger `size`: `1440p` or `4k`.

## When something does not work

- **It will not start:** `check_setup` says whether a browser or ffmpeg is missing. On Windows, `install_missing` gets them; otherwise it gives the command. Ask the user first.
- **It failed or shows no picture:** read the reason. Usually a file did not load, or packages are not installed.
- **"Does not animate by itself":** the page only draws when something calls it. Give it a loop (`renderer.setAnimationLoop`), or a frame function, which also makes seeking instant: `window.fast3js = { frame(t) { /* draw the moment t, in seconds */ } }`.
- **Wrong length or size:** pages rarely say how long they are. Pass `to`, `width` and `height`, or add a `fast3js.json` next to `index.html`: `{ "title": "My film", "seconds": 12, "width": 1080, "height": 1920, "fps": 30, "sound": "music.mp3" }`.
- **Something is missing in the picture:** only one canvas is recorded (the largest WebGL one, or the largest 2D one if there is none), not HTML on top of it. Text belongs in the scene.
- **Motion that follows music or a playing video element** is not controlled; drive it from the time instead.
- **Slow:** other heavy programs share the graphics chip. Mention it; do not close them yourself.
