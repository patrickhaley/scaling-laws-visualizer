# Scaling Laws, Interactively

> A single-page React app that lets you drag a slider and watch the central
> findings of *"Scaling Laws for Neural Language Models"* (Kaplan et al., 2020)
> play out in real time.

[**Open `app.html`**](./app.html) in any modern browser to start exploring.

---

## Background

In January 2020, a team at OpenAI (Jared Kaplan, Sam McCandlish, Tom Henighan,
Tom Brown, Dario Amodei, and others) published [*Scaling Laws for Neural
Language Models*](https://arxiv.org/abs/2001.08361) — a paper that turned out
to be one of the most consequential pieces of empirical AI research of the
decade. They trained hundreds of language models at vastly different sizes
and discovered that performance follows clean, predictable **power laws** in
three resources: model size, dataset size, and compute.

That finding directly motivated the leap from GPT-2 to GPT-3 the following
year, and the "scale is what matters" thesis still shapes how frontier labs
budget training runs today.

This repo is a small companion to a 7CTOs reading-group discussion of the
paper: an interactive single-page app ([`app.html`](./app.html)) that
visualizes the paper's findings so you can feel them rather than just read
about them.

---

## Key findings (the gist)

**Scale is everything.** A language model's performance improves smoothly and
predictably following precise power-law relationships with three key factors:
**model size** (number of parameters), **dataset size**, and the amount of
**compute** used for training. These trends hold across more than seven orders
of magnitude in scale.

**Architecture is secondary.** As long as you control for the total number of
parameters, architectural details — like the model's depth versus its width —
have very little impact on overall performance.

**Bigger models learn faster.** Larger models are significantly more
sample-efficient than smaller ones. They can reach the same level of
performance while processing fewer data points and requiring fewer
optimization steps.

**The optimal strategy.** If you have a fixed compute budget, the most
efficient way to use it is *not* to train a smaller model to full convergence.
Instead, you achieve maximal compute efficiency by **training a very large
model on a relatively modest amount of data and stopping significantly before
it converges**. As more compute becomes available, the vast majority of that
increase should be allocated toward making the model larger.

The recipe in numbers: every time you spend **10× more compute**, the
optimal model gets ~**5× bigger** (N ∝ C<sup>0.73</sup>), the data only
~**2× bigger** (D ∝ C<sup>0.27</sup>), and the training time barely budges
(S ∝ C<sup>0.03</sup>). Errors drop a steady ~**11%** with each 10× of
compute.

---

## What the app does

The visualizer has two layers:

### A primary "scale" slider
One slider drives compute, model size, training data, and prediction errors
together — at the rates above. The track is colored into three zones:

- 🟥 **Too small** — below the regime where these laws produce useful results.
- 🟩 **Empirically validated sweet spot** — the range Kaplan et al. measured
  directly.
- 🟨 **Extrapolated** — past the paper's data; trends predicted to continue,
  but you're betting on extrapolation.

A live status banner names the current zone as you drag.

### "Look under the hood"
A collapsible section with three deeper panels:

1. **The three power laws separately.** Independent log-scale sliders for
   model size *N*, data *D*, and compute *C*, each with its own loss equation
   and a mini-plot. When you move the main slider, these auto-sync to the
   optimal values; if you drag one off-recipe, its card lights up to show how
   far from optimal you are.
2. **The overfitting cliff.** Applies the joint law *L(N, D)* (Eq. 1.5 of the
   paper) and flags the model as **well-fed**, **underfed**, or
   **data-starved** based on the *D ∝ N*<sup>0.74</sup> rule of thumb.
3. **Spending a fixed compute budget.** A side-by-side comparison of the
   compute-optimal split against a naïve "small model trained to convergence"
   counterfactual, plus a stacked bar showing where each 10× of compute should
   go (~73% bigger model, ~24% bigger batch, ~3% more steps).

---

## Running it

There's **no build step**. The app is a single self-contained HTML file that
loads React, Recharts, and Babel-standalone from a CDN.

### Easiest — just open the file

```sh
open app.html        # macOS
xdg-open app.html    # Linux
start app.html       # Windows
```

Or double-click `app.html` in a file browser.

### A bit cleaner — serve over a local HTTP server

Some browsers and ad-blockers handle CDN-loaded scripts more reliably over
`http://` than over `file://`:

```sh
# Python 3
python3 -m http.server 8000

# Node (if you have npx)
npx serve .
```

Then visit <http://localhost:8000/app.html>.

### Hosting on GitHub Pages

Because everything is static, you can host the live demo for free:

1. Push this repo to GitHub.
2. In the repo's **Settings → Pages**, set the source to the `main` branch,
   `/ (root)` folder.
3. Visit `https://<your-username>.github.io/<repo-name>/app.html`.

---

## Files

| File        | Purpose                                                            |
| ----------- | ------------------------------------------------------------------ |
| `app.html`  | The interactive visualizer. Self-contained — no install, no build. |
| `README.md` | This file.                                                         |

---

## Tech notes

- **React 18** and **Recharts 2.12** loaded as UMD bundles from unpkg.
- **Babel-standalone** transpiles the inline JSX in the browser. This is fine
  for a small demo but would not be how you'd ship to production.
- All scaling-law constants and exponents are taken directly from §1.2 and
  Eq. 1.5–1.7 of the paper. The "anchor" values used for absolute axis labels
  in Panel 3 are illustrative — the *relative* scaling between resources
  (which is the paper's actual finding) is exact.

---

## Citation

> Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B. Brown, Benjamin Chess,
> Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei.
> **Scaling Laws for Neural Language Models.** *arXiv:2001.08361*, 2020.
> <https://arxiv.org/abs/2001.08361>
