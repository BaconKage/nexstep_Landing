# NexStep landing page

Landing page for NexStep, one app that shapes itself to each business. Pick a business type (salon, gym, clinic, studio, wedding, fest) and the page re-themes itself around it.

Plain static site with no build step:

- `index.html`: the landing page. GSAP, ScrollTrigger and qrcode-generator load from cdnjs; fonts load from Google Fonts.
- `privacy.html`: the NexStep privacy policy, served at `/privacy`.
- `vercel.json`: turns on clean URLs, so `/privacy` serves `privacy.html`.

## Run locally

```
python -m http.server 4321
```

Then open http://localhost:4321.

## Deploy

Import the repo into Vercel with the "Other" framework preset. There is no build command and the output directory is the repo root.

## Before launch

- Add the App Store link (`LINKS.ios` in `index.html`).
- Send the "Talk to us" form to the leads API. It currently only shows a thank-you message.
