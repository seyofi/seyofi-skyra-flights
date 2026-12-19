# Skyra: concept site for a flight booking portal for a travel agency

A concept landing page designed and built by [Seyofi Intelligent Core](https://seyofi.github.io/seyofi-intelligent-core/) to show the style for this kind of business.

**Live preview:** https://seyofi.github.io/seyofi-skyra-flights/

> **This is a demonstration, not a real business.** Skyra is fictional, the services and prices are samples, and no form sends, stores or charges anything. The page is marked `noindex`. Flights and prices are invented and the search connects to no booking system. Destination and interface images are AI-generated (Gemini), as the site states.

![Skyra](https://raw.githubusercontent.com/seyofi/seyofi-intelligent-core/main/img/skyra.webp)

<!-- Screenshot placeholder: replace with a phone screenshot, e.g. docs/screenshot-phone.png -->

## What it shows

- Interactive flight search and price comparison between airlines (simulated)
- A flight-details page for each destination with three fare packages
- A services page comparing the agency packages
- A jet rendered in Blender

Language: Arabic (RTL). Pages: `index.html`, `flight.html`, `services.html`.

## How it is built

Static HTML, CSS and JavaScript with no build step. 3D: plain WebGL, no libraries. Shared base in `kit/` (styles, motion and the 3D scene). Respects reduced-motion settings.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Want one like it?

This design can be adapted to a real business, with your own brand, texts and photos, and an AI chatbot or WhatsApp automation can be added to it. Contact details are on the [studio page](https://seyofi.github.io/seyofi-intelligent-core/).

© 2026 Seyofi Intelligent Core. Fonts under the SIL Open Font License (see `kit/fonts/`).
