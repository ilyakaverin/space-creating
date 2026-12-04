# creating space

A static page: a pixel heart on a black background.

- No JavaScript, framework, dependencies, build or backend.
- The original 32×32 PNG is embedded in the HTML to avoid a separate image request. The original favicon files are preserved separately.
- The CSS animation respects reduced-motion preferences.
- The local IBM BIOS font is available in `public/fonts/` but is not preloaded or requested by the page while there is no text using it.

## Run locally

Serve the public directory with any static HTTP server, for example:

```sh
python3 -m http.server 3000 --directory public
```

Open http://localhost:3000.

## Deploy

Vercel serves `public/` directly using `vercel.json`. No install or build step is required.

`public/service-worker.js` is temporarily retained at its historical URL to unregister workers from earlier PWA versions. The page does not register or load it.

The former Next.js and passkey backend remain in Git history. The static site does not use the database. Existing database resources and Vercel environment variables can be removed separately after verifying the new deployment and deciding whether any stored data must be retained.
