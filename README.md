# Winner Reveal

Interactive winner announcement page with a word cloud, a Lottie cricket ball that scatters the names diagonally, and an IPL big-screen winner reveal.

## Project structure

```
winner-reveal/
├── index.html        Main entry (everything: HTML, CSS, JS)
├── ball-anim.json    Lottie animation with images embedded as base64
├── vercel.json       Vercel config (caching headers)
├── .gitignore
└── README.md
```

No build step. No npm install. Pure static site.

## Run locally

You cannot just double-click `index.html` because `lottie-web` fetches `ball-anim.json` over HTTP and browsers block that on `file://`. Run any tiny static server:

Option A: Python
```bash
cd winner-reveal
python3 -m http.server 8000
```
Then open http://localhost:8000

Option B: Node
```bash
npx serve .
```

Option C: VS Code → install the "Live Server" extension → right-click `index.html` → Open with Live Server.

## Deploy to Vercel

### Easiest (drag and drop)
1. Go to https://vercel.com/new
2. Drag the `winner-reveal` folder into the upload area
3. Click Deploy. Done.

### Via GitHub
1. Push this folder to a GitHub repo
2. On Vercel, click "Add New Project" → import the repo
3. Framework preset: "Other" (or it auto-detects as a static site)
4. Build command: leave empty
5. Output directory: leave as `.` or empty
6. Click Deploy

### Via CLI
```bash
npm i -g vercel
cd winner-reveal
vercel
```

## Customising

Open `index.html` and find the CONFIG block near the top of the `<script>`:

```js
const PARTICIPANTS = [
  "Aarav Mehta", "Priya Nair", "Rahul Sharma", ...
];
const WINNER = "Rahul Sharma";
```

For the big winner display, also update this inside the body:
```html
<div id="wname">RAHUL<br>SHARMA</div>
```

To tweak timings, edit the `DURATIONS` array:
```js
const DURATIONS = [7000, 2400, 2000];
//                 cloud  ball  rise   (in ms)
```

## How it works

The whole thing is one HTML file with a `<canvas>` for the word cloud and a positioned `<div>` for the Lottie ball.

Phase flow:
1. Word cloud (~7s) — names drift smoothly with fixed colours and velocities
2. Lottie ball (~2.4s) — flies diagonally bottom-left to top-right, scattering nearby words via a proximity check
3. Winner rises (~2s) — one winner word glides to centre, scales up, glows gold
4. IPL big-screen overlay slams in with corner brackets, gradient name, glitch lines

The Lottie ball animation is in `ball-anim.json`. All three image assets (cricket ball, fire effect, "To Get A Surprise" text) are embedded as base64 data URIs so there are no external image paths to manage.

## Browser support

Modern browsers (Chrome, Edge, Firefox, Safari). The animation uses canvas, CSS animations, and `lottie-web` from CDN.
