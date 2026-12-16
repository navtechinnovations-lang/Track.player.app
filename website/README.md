# Track.player marketing website

This is the standalone static marketing site. It has no application runtime, JavaScript framework, or dependency on the mobile app.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server, for example:

```sh
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy independently to Vercel

Import this website repository and leave Vercel's Root Directory at the repository root (`.`). Choose **Other** as the framework preset; no build command or output directory is required. Vercel serves `index.html` as a static site.

The contact action currently opens an email addressed to `hello@track.player.app`. Configure that mailbox or change the address in `index.html` before publishing. There is no waitlist form or waitlist backend.

## Editing

The page uses standalone HTML and CSS. Keep app source, dependencies, and deployment settings in the separate `mobile/` project.
