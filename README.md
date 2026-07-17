# Digital Love Letter

An interactive digital love-letter generator — write a message, pick a color theme, and get a shareable link. Opening that link plays an animated envelope-and-card reveal with your custom message, addressed to whoever you sent it to.

Built with vanilla HTML, CSS & JavaScript — no frameworks, no backend. The message and recipient name are encoded directly into the URL, so every letter is just a link.

**🔗 Live demo:** https://5amuel02.github.io/digital-love-letter/

## How it works

1. **Compose** — enter a name, a message, and pick a theme (pink / purple / blue)
2. **Share** — the app generates a link with your letter encoded in the URL and gives you a "copy link" button
3. **Reveal** — whoever opens that link sees an animated envelope; clicking it opens a card with a typewriter-animated message, floating hearts, and background music

## Features

- Shareable, stateless letters — no database, the message lives entirely in the URL
- Typewriter text animation on reveal
- Three color themes affecting the whole UI (envelope, card, particles)
- Background music with a visible mute/unmute toggle (works around browser autoplay restrictions)
- Fully responsive, single-file implementation
