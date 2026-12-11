# Per-second pricing, recorded 11 December 2026

Four providers, one metric: what one **generated second** costs, so a 45-second clip can be priced before it is rendered. Credit packs change; treat every row as *list price on the date above*, not as a quote.

| Provider | Model | Output | Credits per second | Pack price as listed | ≈ USD per second |
|---|---|---|---|---|---|
| WanMint | HappyWan | 480p | 10 | 250 credits / $4.99 | ≈ $0.20 |
| WanMint | HappyWan | 720p | 20 | 250 credits / $4.99 | ≈ $0.40 |
| WanMint | HappyWan | 1080p | 40 | 250 credits / $4.99 | ≈ $0.80 |
| Runway | HappyWan | 1080p | 20 | 625 credits / $15 | ≈ $0.48 |
| Runway | Gen-4.5 | 1080p | 12 | 625 credits / $15 | ≈ $0.29 |
| Kling | Video 3.0, native audio | 1080p | 12 | 660 credits / $10 | ≈ $0.18 |
| Kling | Video 3.0, silent | 720p | 6 | 660 credits / $10 | ≈ $0.09 |

## Why this table is here, including the row that hurts

WanMint is the most expensive per second on this table at 1080p, and it is the same model as the Runway row above it. Deleting that row would make this page read better and be worth less. If you are choosing a provider, the honest comparison is cost per *usable* second: a cheap clip that has to be re-rolled three times costs more than an expensive one that lands.

## How to use it

1. Price the clip at the resolution you will actually ship, not the one you will test in.
2. Add re-rolls. Multi-shot work rarely lands first try; a factor of 1.5–2x on a 7-shot script is realistic.
3. A 45-second script is 6–8 shots. Cost the shots, not the runtime.

## Worked example: one 45s seven-shot clip

| Resolution | Credits | At WanMint list price | With one re-roll (×2) |
|---|---|---|---|
| 480p | 450 | ≈ $9.00 | ≈ $18.00 |
| 720p | 900 | ≈ $18.00 | ≈ $36.00 |
| 1080p | 1800 | ≈ $36.00 | ≈ $72.00 |

The practical reading: 480p is cheap enough to iterate freely, 1080p is a decision you make once the shot list is locked. That is the whole argument for rendering shot 1 and shot 7 at 480p first — if the first and last frames do not hold, the 1080p render is money spent on a broken clip.

## Sources

- WanMint pricing and credit packs: https://wanmint.com
- Prompt guide with the twelve 45s shot lists these numbers are computed against: https://wanmint.com/happywan-prompt-guide
- Structure notes for 45s multi-shot scripts: `README.md` in this repository together with `12-45s-templates.md`

Corrections welcome as issues: if a provider changes a pack price, the row is wrong and should be fixed rather than left to age.
