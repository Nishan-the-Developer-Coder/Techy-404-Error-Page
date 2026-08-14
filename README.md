# 🛸 404: Signal Lost

An interactive, funny 404 error page — the missing page got abducted by a UFO, and it's not coming back. Drop it into any static site (GitHub Pages, Netlify, Vercel, plain Apache/Nginx) as a real 404 handler in under a minute.

![Preview of the 404 page: a UFO hovering over glitchy "404" text, with buttons "Beam me home" and "Tell me a cosmic joke"](screenshots/preview.png)

## ✨ Features

- **Runaway button** — hover near "Beam me home" and it dodges the cursor a few times before giving up. Fully keyboard-operable (Tab + Enter always works, no dodging).
- **Periodic abduction** — every few seconds the UFO beams up the little wandering astronaut, because why not.
- **Joke terminal** — click "Tell me a cosmic joke" for a rotating set of one-liners in a retro terminal readout.
- **Hidden easter egg** — try ↑ ↑ ↓ ↓ on your keyboard.
- **Zero dependencies** — one self-contained `index.html`. No build step, no npm install, no framework.
- **Accessible by default** — visible focus states, `aria-live` status updates, and full `prefers-reduced-motion` support (all animation and the dodge behavior are disabled automatically).
- **Responsive** — comfortable from a small phone up to an ultrawide monitor.

## 🚀 Quick start

### Preview it locally
Just open the file in a browser — no server required:

```bash
open index.html      # macOS
xdg-open index.html  # Linux
start index.html     # Windows
```

### Use it as your real 404 page

| Host | What to do |
|---|---|
| **GitHub Pages** | Rename the file to `404.html` and commit it to the root of your repo (or `/docs` if that's your Pages source). GitHub Pages serves it automatically for any unmatched URL. |
| **Netlify** | Same idea — a `404.html` at your publish directory root is served automatically. |
| **Vercel** | Add `404.html` to your `public/` folder. |
| **Apache** | Add `ErrorDocument 404 /404.html` to your `.htaccess`. |
| **Nginx** | Add `error_page 404 /404.html;` to your server block. |

## 📁 Project structure

```
.
├── index.html              # the whole page — markup, styles, and script in one file
├── README.md                # you're reading it
├── CONTRIBUTING.md          # how to propose changes
├── LICENSE                  # MIT
└── screenshots/
    └── preview.png           # preview image used above
```

## 🎨 Customizing it

Everything lives in `index.html`, organized top to bottom:

- **Colors & fonts** — CSS custom properties at the top of the `<style>` block (`--bg-void`, `--accent-alien`, `--accent-beam`, `--accent-star`, etc.), plus the Google Fonts `<link>` in `<head>` (Space Grotesk, Space Mono, Inter).
- **Copy** — the headline, subtext, and the `jokes` array near the bottom of the `<script>` block.
- **Animation timing** — the abduction interval, dodge count, and glitch keyframes are all clearly labeled with short comments-free but descriptively named CSS/JS you can tweak directly (`maxDodges`, the `setInterval(runAbduction, 6500)` line, etc.).

No build tooling is involved — edit, save, refresh.

## ♿ Accessibility

- All interactive elements are reachable and operable by keyboard alone.
- The "Beam me home" button only dodges on mouse hover; keyboard focus always lets you activate it directly.
- Status changes (dodge count, joke text) are announced via `aria-live="polite"`.
- Every animation, including the button dodge and the UFO abduction loop, is disabled when the OS-level "reduce motion" preference is set.

## 🤝 Contributing

Bug reports, new jokes, and tasteful new easter eggs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

MIT — see [LICENSE](LICENSE). Do whatever you'd like with it.
