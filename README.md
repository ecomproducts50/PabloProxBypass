# Pablo Prox

Node server that hosts the Pablo Prox page. It runs two web proxies side by side:

- **Ultraviolet** (with Epoxy and a Wisp tunnel), the default.
- **Scramjet** (with libcurl and the same Wisp tunnel), used automatically if Ultraviolet glitches.

In Settings → Proxy you can pick which one is the Primary Proxy, and turn the automatic switch to the other one on or off.

## Features

- **Games** button next to Settings (controller icon). It shows every game in the GN Math library (about 900) as a grid of rounded cover squares, with a search box and a library dropdown at the top right (All by default). Click a game to play it right on the page. Games load straight from GitHub and jsDelivr in the player's browser, not through the proxy, so there is nothing extra to host. Each game runs in a sandboxed frame, with small stand-ins for storage and cookies so games that expect them don't crash (saves last until the game is closed). Unity games work in it. If a game will not start or save, the shield button on its bar turns on Compatibility mode. To add another library later, add an entry to `LIBS` in `public/index.html`.
- **Anti-redirect** (Settings → "Anti-redirect"): uses the browser's own "Leave site?" prompt. It is on from the first moment, the opening screen included, and covers closing the tab, reloading, typing a new address, and the Back and Forward arrows. Chrome only shows that prompt after the person has clicked or pressed a key on the page once, and no site can get around that. Anything that tries to send the tab somewhere else on its own (a script, a link, a form, a refresh tag, or a frame pointing at the top page) is stopped first and an on-page "Leave site?" box asks, with no earlier click needed (Chrome 102 or newer). Settings → "Test the prompt" shows it on demand (it also turns the setting back on if it was off) and prints a short check line: setting on, prompt registered, click seen, own tab, browser version. The prompt code sits in its own small script so it keeps working even if something else on the page fails. The first time this build loads it switches the setting on once, in case an older build left it off; turning it off afterwards sticks. "Prompt style" can also add an on-page "Leave without saving changes?" box for the Back and Forward arrows (the browser's own wording can't be changed, and closing or reloading always uses the browser's prompt). Untick the setting to turn it off.
- **Tab cloak** presets use each site's real icon and title. You can also type an icon URL or upload an image for a custom icon.
- Text is not selectable anywhere except the placeholder opening (`public/intro.html`) and the input boxes.

## Run locally

```
npm install
npm start
```

Open http://localhost:8080 in a Chromium based browser. The port comes from the `PORT` environment variable and defaults to 8080.

## Deploy from GitHub

There is no build step. Any Node 20+ host works:

- **Railway**: push this folder to a GitHub repo, create a new project from the repo, and deploy. Railway sets `PORT` and runs `npm install` then `npm start` on its own.
- **Render**: create a Web Service from the repo (Build: `npm install`, Start: `npm start`), or use `render.yaml`.
- **Bonto or another Node host**: set the build command to `npm install` and the start command to `npm start`.

Commit `package-lock.json` along with the rest so the host installs the same versions. Do not commit `node_modules` (it is in `.gitignore`).

The page needs HTTPS (or localhost) for the service workers, which these hosts provide. The host must also allow WebSocket connections, since the Wisp tunnel is at `/wisp/`.

## How it is wired

| Path | What |
| --- | --- |
| `/uv/` | Ultraviolet files and its service worker (`/uv/sw.js`, scope `/uv/`) |
| `/sj-sw.js` | Scramjet service worker (scope `/`) |
| `/scramjet/`, `/controller/` | Scramjet core and controller |
| `/libcurl/`, `/epoxy/`, `/baremux/` | Transports and the bare-mux worker |
| `/wisp/` | Wisp WebSocket tunnel |

## If the site says "Not Found"

1. Open `https://your-site/healthz`. If it says `ok`, the server is fine and the problem is elsewhere. If it still says Not Found, your host is not reaching the server.
2. Check the GitHub repo. Its top level must show `package.json`, `server.js` and the `public` folder directly. If they are inside another folder (for example `pablo-prox/`), either move them up or set the host's Root Directory to that folder.
3. Check the host's deploy log. The start command must be `npm start`, and the port must be the one the host gives the app (`PORT`, or `SERVER_PORT` on some panel hosts).

## Notes

- The Wisp server (`wisp-server-node`) does not stop clients from reaching private or internal addresses. If your host has an internal network you care about, consider switching to `@mercuryworkshop/wisp-js` and blocking private ranges.
- The Games page needs the player's network to reach `cdn.jsdelivr.net` or `raw.githubusercontent.com`. If a network blocks both, the grid shows a "Couldn't load the games" message with a Try again button.
- Compatibility mode runs a game with the same origin as this site, so only use it for games you trust.
