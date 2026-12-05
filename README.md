# Rainy Night Café 🌧️🐈‍⬛

A cozy pixel-art study café with a Pomodoro timer, a lofi radio, and a few cats who are surprisingly good company.
The rain keeps falling, customers come and go, and the cats nap, stretch and yawn while you focus.

**Live demo:** https://mirimgo.github.io/pomodoro-cafe/

<!-- Add a screenshot or GIF here once you have one:
![Rainy Night Café](images/screenshot.png)
-->

## Features

**Pomodoro timer**
- 25 or 50 minute focus sessions, with a matching 5 or 10 minute break
- Soft chimes when a session ends (a glass clink after focus, a cup tap after a break)
- Daily progress saved in your browser: completed sessions, focus time, break time, plus a Monday–Sunday chart
- Works in the background: the timer uses the real clock, so switching tabs never throws it off

**Cats that react to your timer**
- They fall asleep one by one when you start focusing, and breathe gently while you work
- They stretch and look around when a session ends, and yawn or flick their tails during breaks
- Finish a 50 minute session and one of them hops down from the table as a small reward
- Throughout the day they groom, nap, wander across the floor, and curl up together

**A café that feels alive**
- Rain, slow-drifting clouds, twinkling city lights, and the occasional pedestrian with an umbrella
- A very rare, very gentle flash of lightning (turned off automatically for people who prefer reduced motion)
- Four kinds of customers (a reader, a laptop worker, a coffee lover, and someone watching the rain) who stay for 50–150 minutes and are still there after a page refresh
- Customers notice the cats: they glance over, smile at sleeping cats, and sometimes reach out to pet one

**Lofi radio**
- Plays a random track from a playlist you control, with next-track and volume controls

**Made to be comfortable**
- Layout adapts to landscape and portrait screens
- Respects the `prefers-reduced-motion` setting
- Ambient events pause while the tab is hidden, so nothing piles up in the background

## How it's built

No frameworks, no build step, no dependencies. Just one HTML file and a tiny playlist file.

- **Pixel art as text:** every sprite (cats, customers, furniture) is a grid of characters that gets rendered into SVG, so it is easy to edit and tweak
- **Animation:** CSS animations and the Web Animations API, with all sizes in container-query units so the whole scene scales together
- **Sound:** chimes are synthesized in the browser with the Web Audio API (no audio files)
- **Music:** the YouTube IFrame API, with the video hidden so only the sound plays
- **Storage:** `localStorage` for progress records and café visitors
- **Scheduling:** all ambient events share one small scheduler with random intervals, so only one major event happens at a time

## Run it

Open `index.html` in a browser, or visit the live demo above.
(The lofi radio needs the site to be served over `https`, so it works on the live demo but not when you open the file directly.)

Handy flags for trying things out, added to the end of the address:
- `?fast` makes 1 minute pass in 1 second
- `?events` makes ambient events happen much more often

## Make it yours

Edit `playlist.js` and list the YouTube links you want the radio to pick from:

~~~js
const PLAYLIST = [
  "https://www.youtube.com/watch?v=...",
];
~~~

## Credits

- UI font: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License)
- Number font: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) (SIL Open Font License)
- Lofi music is streamed from YouTube and belongs to its creators
- Built as a hands-on learning project, developed step by step together with an AI assistant

## Project files

~~~
index.html     the whole café: markup, styles and scripts
playlist.js    the YouTube links for the radio
~~~
