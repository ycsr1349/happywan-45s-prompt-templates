# HappyWan 45s Prompt Templates

Twelve shot-by-shot prompt templates for **45-second multi-shot video on HappyWan** — the model chain that keeps native audio and lip-sync across shots instead of resetting per clip.

Long clips fail for three reasons, none of them "the model is bad": the shot list has no continuity anchor, the reference image drifts between shots, and the run is priced after the fact instead of before. These templates fix the first two. For the third, the cost model is below.

- **Online generator + prompt builder:** <https://wanmint.com>
- **Full walkthrough with the sample renders:** <https://wanmint.com/happywan-prompt-guide>
- **All twelve templates, one row each:** [`12-45s-templates.md`](12-45s-templates.md)
- **Read it as a web page, no GitHub account needed:** <https://ycsr1349.github.io/happywan-45s-prompt-templates/> — the same method, price table and failure notes, rendered for people who will never open a repo.

**Before you copy a shot list, read the page that matches your problem:**

- Try it free first, 50 credits and no card: <https://wanmint.com/happywan-free>
- Render stuck, slow or failed, and what actually fixes it: <https://wanmint.com/happywan-not-working>
- Higgsfield vs WanMint, access route and per-second cost: <https://wanmint.com/happywan-higgsfield>
- Coming from VidoGrid and want 45s multi-shot instead: <https://wanmint.com/vidogrid-ai-alternative>

---

## What "45 seconds" actually means

HappyWan renders short clips — 5s and 10s per call in most workflows. A 45-second piece is therefore **6 to 12 calls**, not one prompt. Treat the shot as the unit:

```
duration + subject + action + camera + continuity anchor
```

The continuity anchor is the line that survives from shot one to shot twelve: wardrobe, prop, palette, light direction. Drop it and the character changes jackets at 0:20.

| Shots | Segment length | Best for |
|---|---|---|
| 9 × 5s | 5s each | ads, where every cut is intentional |
| 6 × 7.5s | mixed | explainers, walkthroughs |
| 5 × 9s | longer holds | dialogue and lip-sync scenes |

---

## The twelve templates

| # | Template | Shots | Workflow | Best for |
|---|---|---|---|---|
| 01 | Prism fluid transformation | 6 | T2V | abstract brand films, transitions |
| 02 | Female director talking to camera | 5 | T2V + lip-sync | explainer openers, founder videos |
| 03 | Fog-covered architecture at dawn | 6 | T2V | real-estate, studio reels |
| 04 | Perfume bottle turntable | 6 | I2V (first frame) | product ads, e-commerce |
| 05 | Iris macro bloom | 5 | I2V (first frame) | beauty, botanical, calm content |
| 06 | Sneaker drop, three angles | 7 | I2V + T2V | streetwear, launches |
| 07 | Coffee pour, steam study | 6 | T2V | food and beverage |
| 08 | Street interview, two speakers | 8 | T2V + lip-sync + audio | social proof clips |
| 09 | Product demo with hands | 9 | I2V + start/end frame | SaaS and hardware demos |
| 10 | Night city drive | 6 | I2V (first frame) | automotive, mood reels |
| 11 | Mascot walking loop | 5 | T2V | game and app promos |
| 12 | Before/after renovation | 6 | I2V start/end pairs | home services, interiors |

Full shot lists for all twelve are in [`12-45s-templates.md`](12-45s-templates.md).

---

## Three templates, written out

### 01 · Prism fluid transformation (6 shots, text-to-video)

Continuity anchor: `single glass prism, cool teal-to-amber palette, shallow depth of field, no cuts to black`.

| Shot | Seconds | Prompt |
|---|---|---|
| 1 | 5 | Slow macro push on a glass prism on wet black stone; a teal light enters from camera-left and splits into three beams. |
| 2 | 5 | The beams thicken into ribbons of liquid glass; camera cranes up slowly, ribbons keep the same teal-to-amber gradient. |
| 3 | 5 | Ribbons fold into a loose knot; the prism stays in frame bottom-right as the anchor object. |
| 4 | 5 | The knot collapses into a single amber droplet that falls out of frame; hold on the empty wet stone. |
| 5 | 5 | The droplet re-enters from top, expands into a sheet of liquid glass that fills the frame. |
| 6 | 5 | The sheet peels back and reforms the original prism, matching shot 1 framing exactly. |

The last shot is the important one: returning to the opening frame is what makes six generations read as one take.

### 02 · Female director talking to camera (5 shots, native audio + lip-sync)

Continuity anchor: `same woman, navy blazer, no jewellery, 35mm lens, soft window light camera-right, seated at a wooden desk`.

| Shot | Seconds | Prompt |
|---|---|---|
| 1 | 6 | Medium shot, she looks up from notes and speaks to camera: "We shot this in one afternoon." Lip-sync to the provided audio line. |
| 2 | 8 | Cut to a closer angle, same light; she continues, hands moving once, no change of wardrobe. |
| 3 | 10 | Wider shot showing the desk and a monitor; she turns slightly, still speaking. |
| 4 | 12 | Slow push in while she explains the cost of a retake; keep the same framing centre. |
| 5 | 9 | Return to the shot-1 angle and framing; she finishes the sentence and holds the look. |

Give the model the full audio track up front. Splitting the line AFTER generation is how lip-sync ends up half a second out at the seams.

### 04 · Perfume bottle turntable (6 shots, image-to-video)

Continuity anchor: `same bottle, same label position, same stone plinth, same hard key light at 45°, condensation beads on glass`.

| Shot | Seconds | Prompt |
|---|---|---|
| 1 | 5 | Use the supplied bottle photo as first frame. 20° clockwise turntable, light sweeps across the label once. |
| 2 | 5 | Continue the rotation from the last frame; keep condensation and label legible. |
| 3 | 6 | Cut to a 45° high angle, same plinth, same light direction. |
| 4 | 6 | Slow orbit to the back of the bottle; the label stays in the same position relative to the glass. |
| 5 | 8 | Water droplets fall onto the plinth and settle; bottle does not move. |
| 6 | 5 | Return to the shot-1 angle for a clean end card. |

For I2V, reuse the **previous shot's final frame** as the next shot's first frame. That single habit removes most of the drift people blame on the model.

---

## Price per second, before you render

Every mainstream video model now bills by the second, and resolution multiplies the rate by 2–4×. A 480p draft pass and a 1080p final are separate budgets.

Checked 2026-12-11. Credits are converted with the plan price each provider publishes; rates move, so re-check before quoting a client.

| Provider | Model / mode | Res | Credits per second | Plan used for the USD figure | Implied USD / s |
|---|---|---|---|---|---|
| WanMint | HappyWan, pay-as-you-go | 480p | 10 | 250 credits / $4.99 | ≈ $0.20 |
| WanMint | HappyWan, pay-as-you-go | 720p | 20 | 250 credits / $4.99 | ≈ $0.40 |
| WanMint | HappyWan, pay-as-you-go | 1080p | 40 | 250 credits / $4.99 | ≈ $0.80 |
| Runway | HappyWan 1080p | 1080p | 20 (100 per 5s) | Standard, 625 credits / $15 | ≈ $0.48 |
| Runway | Gen-4.5 | 720p | 12 | Standard, 625 credits / $15 | ≈ $0.29 |
| Kling | VIDEO 3.0, native audio | 1080p | 12 | Standard, 660 credits / $10 | ≈ $0.18 |
| Kling | VIDEO 3.0, no audio | 720p | 6 | Standard, 660 credits / $10 | ≈ $0.09 |

Sources: WanMint pricing page and its credit pack; Runway pricing page (HappyWan 1080p listed at 100 credits per 5s); Kling VIDEO 3.0 model guide (per-second credit table); Kling standard plan credit price. Subscription credit valuations are amortised, not marginal cost.

**What a 45-second piece costs at 1080p**, 9 shots × 5s:

| Path | Math | Approx |
|---|---|---|
| Draft at 480p, then final at 1080p | 45s × $0.20 + 45s × $0.80 | ≈ $45 |
| Straight to 1080p | 45s × $0.80 | ≈ $36 |
| Two takes on every shot | 90s × $0.80 | ≈ $72 |

That is the number nobody puts in the prompt guide, and it is the number that decides whether a client project is profitable.

The same table, as a standalone file you can link to or quote: [`pricing-per-second.md`](pricing-per-second.md). It is dated rather than timeless, because every one of those rates moves.

---

## How to use this repo

1. Pick a template, copy the shot table into your own notes.
2. Fill the continuity anchor first, before writing any shot.
3. Generate shot 1, then feed its final frame into shot 2 — for every template marked I2V.
4. Draft every shot at the lowest resolution, approve the cut, then re-render only the approved shots at 1080p.

The templates are prompts, not magic. Two of the twelve will fit any given brand; the rest are there so you don't start from a blank page.

## Correction and contribution

Prices and model behaviour change monthly. Open an issue with the provider, the plan, the date and a screenshot of the billing table, and the table gets updated. Template additions are welcome if they follow the same `duration + subject + action + camera + continuity anchor` format.
