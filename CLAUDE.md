# askglance.app (Glance's website)

The website for Glance. The app itself is in the separate repo LCantos19/glance (on this Mac: ~/Documents/AI/Glance). Lucas (Grade 11, IB) built Glance. Keep answers to him short and plain. In writing for him, don't use "This" as a vague opener and don't use the verb "show".

## Rules
- **The privacy policy must stay true.** It describes what the app and its server do. Before changing `privacy.html`, or when the app starts keeping or sending something new, read `docs/website.md` in the Glance repo (the checked facts), and update the date at the top.
- **Match the app's look.** Colors, radii, buttons, the segmented toggle (`.mode`) and the ring logo (`.brand-mark`) come from the app's `styles.css`. Light and dark mode both. Check at 390 px wide.
- `public/img/bar-light.png` and `bar-dark.png` are the real bar (the app's own HTML and CSS) with an example answer, rendered at 400 px wide and 2x. Rebuild them if the bar's design changes.
- Every page credits Claude Code ("Made with help from Claude Code"). Don't add "built by Lucas, a high school student".
- **Downloads:** buttons link to `releases/latest/download/Glance-arm64.dmg` and `Glance-x64.dmg`. Never commit `.dmg` files (GitHub refuses files over 100 MB); attach them to a GitHub Release.
- While Google sign-in is in Testing mode, the download section must say sign-in is for invited testers only.
- Contact: hello@askglance.app (Cloudflare Email Routing to Lucas's inbox).
- Git remote: https://github.com/LCantos19/glancewebsite.git (public). Pushing from Claude Code fails; Lucas pushes from his own Terminal.
