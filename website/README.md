# Track.player marketing website

This is the standalone static marketing site. It has no application runtime, JavaScript framework, or dependency on the mobile app.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server, for example:

```sh
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy independently to Vercel

Import the `Track.player.app` GitHub repository and leave Vercel's **Root Directory** at the repository root (`.`). The root `vercel.json` selects the `website` folder as the static output; no build or install step is needed. If you have overridden the framework or output directory in Vercel project settings, reset those settings so the repository configuration applies.

The contact action currently opens an email addressed to `hello@track.player.app`. Configure that mailbox or change the address in `index.html` before publishing. There is no waitlist form or waitlist backend.

## Editing

The page uses standalone HTML and CSS. Keep app source, dependencies, and deployment settings in the separate `mobile/` project.
