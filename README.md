# creating space

A static HTML page with a pixel heart on a black background, animated with CSS. No JavaScript, service workers, frameworks, dependencies, backend or build step.

The original IBM BIOS font is preserved in `public/fonts/` and is not requested until used by visible text.

## Run locally

```sh
python3 -m http.server 3000 --directory public
```

Open http://localhost:3000.

## Deploy

Vercel serves `public/` directly using `vercel.json`, without install or build steps.

The previous application remains in Git history. External database resources and environment variables are not used by this site and are not deleted by this migration. Previously installed service workers may remain in returning visitors' browsers until removed there.
