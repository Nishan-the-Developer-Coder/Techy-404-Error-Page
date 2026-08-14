# Contributing

Thanks for considering a contribution to this 404 page — small, focused pull requests are very welcome.

## Ways to contribute

- **Report a bug** — broken layout, a keyboard trap, an animation that doesn't respect reduced motion, etc.
- **Add a joke** — the joke list always has room for one more. See below for the format.
- **Propose an easter egg** — small, discoverable, and optional. Nothing that blocks or delays the main content.
- **Improve accessibility** — contrast, focus order, screen reader announcements.
- **Fix cross-browser quirks** — this page intentionally avoids a build step, so fixes should stay plain HTML/CSS/JS.

## Before you start

For anything bigger than a typo fix or a one-line joke addition, please open an issue first describing what you'd like to change. That way we can agree on the approach before you put time into it.

## Development setup

There's no build step. Clone the repo and open `index.html` directly in a browser:

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open index.html      # macOS
xdg-open index.html  # Linux
start index.html     # Windows
```

## Adding a joke

Jokes live in the `jokes` array inside the `<script>` block near the bottom of `index.html`:

```js
var jokes = [
  "Why did the developer navigate into deep space? To find better light.",
  // add yours here
];
```

Guidelines for jokes:
- Keep it to one line, under ~120 characters — it needs to fit the terminal box without wrapping awkwardly.
- Space/glitch/404 themed fits best, but a good general programmer joke is fine too.
- Keep it family-friendly.

## Style guidelines

- **No build tooling, no frameworks, no dependencies.** This project's whole point is that it's one file you can drop anywhere. Keep it that way.
- **Respect `prefers-reduced-motion`.** Any new animation must be skipped or shortened when that media query matches — see the existing block near the bottom of the `<style>` section for the pattern.
- **Keep it keyboard-accessible.** Anything clickable needs a visible focus state and must work with keyboard alone, not just mouse hover.
- **Match the existing tone.** Copy should be short, dry-funny, and never mean-spirited — including error text.

## Submitting a pull request

1. Fork the repo and create a branch from `main`.
2. Make your change in `index.html` (and update `README.md` if behavior changes).
3. Test in at least one desktop and one mobile-width browser view, and check with reduced-motion enabled.
4. Open a pull request describing what changed and why. A short screen recording or before/after screenshot is appreciated for anything visual.

## Code of conduct

Be kind, be constructive, assume good faith. Disagreements about implementation are fine; disrespect isn't.
