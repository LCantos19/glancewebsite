# askglance.app

The website for [Glance](https://askglance.app), a Mac app that watches and listens to class with you, answers your questions from what was on screen and what was said, and writes your notes.

Made with help from Claude Code.

- `public/`: the pages (`index.html`, `privacy.html`), `style.css` and pictures. No build step.
- Hosting: Cloudflare. Every push to `main` updates askglance.app.
- Downloads: the `.dmg` files are attached to this repo's [Releases](../../releases) (`Glance-arm64.dmg`, `Glance-x64.dmg`); the buttons link to the latest release.

Preview on your Mac:

```bash
cd public && python3 -m http.server 8456 --bind 127.0.0.1
```

Then open http://127.0.0.1:8456.
