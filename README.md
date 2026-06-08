# fanlynk — consumer site

Marketing + product site for **fanlynk**, a pay-per-minute video call platform between fans and the AI clones of the creators they follow. This is the consumer-facing side (fan flow). Creator onboarding lives on a separate site.

## Stack

Plain HTML + a single CSS file. No build step. Serve as static.

```bash
python3 -m http.server 8000
# open http://localhost:8000/fanz-live.html
```

## Routes

| File | Purpose |
| --- | --- |
| `fanz-live.html` | Home — hero + iPhone mockup of the FYP UI, stats ticker, 4-tile creator showcase, final CTA |
| `creators.html` | Browse all creators — search + filter chips + 16 creator tiles |
| `creator.html` | Individual creator profile (Maeve example) — rate-block, pre-paid bundles, stats, topics, testimonials, related creators |
| `how.html` | How it works — 3-step explainer + 4 explainer cards + FAQ |
| `help.html` | Help center — 4 topic cards + grouped FAQs |
| `trust-safety.html` | Trust & safety — 6 commitment cards + reporting flow + safety FAQs |
| `about.html` | About — mission, stats, values, team grid, backers |
| `press.html` | Press — fast facts + coverage cards + brand assets |
| `styles.css` | All shared styles |

## Theme

**Editorial dark.** Deep maroon-tinted near-black, Playfair Display serif for every headline (italic + pink→orange gradient text-clip for the signature accent moments — "FACE TO FACE", "go talk to them", "start talking"), Inter body, JetBrains Mono tracked-caps labels with `✦` sparkle bullets. Pink-orange gradient pill CTAs. Rounded glass cards with soft pink shadows on hover.

## Design tokens

Live in `:root` at the top of `styles.css`. Palette:
- `--bg #0d0510` (page)
- `--bg-card #1f0c1a` (cards)
- `--pink #ff7ab0` · `--orange #ffaa78` · `--lavender #c89ee0`
- `--grad-text` for the gradient italic accent
- `--text #f5ecee` warm cream

## Connecting to the creator site

The nav currently has no "for creators" link — that's intentional; the creator side lives elsewhere. To wire it up, add an outbound link in the nav and footer of every HTML file. Example:

```html
<a href="https://creators.fanlynk.com" target="_blank">for creators ↗</a>
```

The following pages are leftover from the unified site and currently unreachable from nav:
- `for-creators.html`, `for-agencies.html`, `apply.html`, `login.html`, `payments.html`

Delete them once the external creator site is live, or repoint internal links to the external URL.

## Misc

- `nona.jpg` was used as a placeholder photo in the iPhone mockup but has been removed from the live demo (now shows a gradient placeholder). Kept in repo for reference.
- `mocks.html` is a 6-theme comparison page (brutalist terminal / editorial print / risograph / bauhaus / cyberpunk CRT / newspaper tabloid) — useful if the visual direction ever needs to be revisited.
