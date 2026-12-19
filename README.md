# labs.nilleb.co

nillebco labs — static site on GitHub Pages.

| Page | File |
|---|---|
| Lab home | `index.html` |
| Filament colours in stock | `filaments.html` — source of truth: brain vault `nillebco/Documentation/Prusa filament colors.html` (copy the `.grid` cards over, keep the back link) |
| ESP32 voice assistant | `esp32-assistant.html` |
| Pagecast (browser extension) | `pagecast.html` — screenshot in `assets/pagecast-palette.png`, copied from `~/dev/nillebco/pagecast/store/screens/01-palette-1280x800.png` |
| Pressto (macOS experiment, ex Scoot fork) | `pressto.html` (`scoot.html` redirects) — the accessibility-tree palette experiment; source at `~/dev/nillebco/scoot` (GitHub `nillebco/pressto`, fork of `mjrusso/scoot`) |

Sections on the home page: **Hardware** (3D printing, ESP32 assistant) and **Usability improvements**
(Pagecast, tessera, the Raycast window switcher). Keep new desktop/browser tooling in the second one.
**Hosted services** lists what we run (todo/Vikunja is production; Matins, analytics, connect beta;
short links internal); the source of truth is the supervisor's `services/` manifests.

Shared styles: `assets/labs.css`. Push to `main` to publish. `labs.nilleb.com` redirects here (Cloudflare).
