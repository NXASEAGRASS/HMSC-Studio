# HMSC Studio

**A tutorial for the specification decisions an HMSC analysis requires. It does not fit
models and performs no statistical computation — it writes the R code for you to run
yourself.**

You answer questions about your data and your study design on the left; a complete,
runnable Hmsc pipeline rewrites itself on the right as you go. Every step explains the
choice you are making, what it costs, how it can fail, and where the claim comes from in
Ovaskainen & Abrego (2020), *Joint Species Distribution Modelling*.

## Status

Early development, and not yet validated in the sense that matters. Read the
[Verification](#verification) section before relying on any of the guidance. What is
being done about it is described there too, including which claims are backed by a
citation, which are backed by a test, and which are currently backed by neither.

## Why it exists

There are four layers between an ecological question and a fitted model:

| Layer | Question | Served by |
|---|---|---|
| Understand | What is a latent factor? What does Omega mean? | Ovaskainen & Abrego (2020), the methods papers |
| **Specify** | **Which random levels? Which likelihood? What does each choice cost, and how does it fail?** | **this tool** |
| Operate | Load data, set parameters, run, export, compare | the Hmsc vignettes; JSDM Studio |
| Compute | MCMC and the arithmetic | the Hmsc R package |

A parameter panel lets you set a value; it does not tell you which value, why, or what it
costs if you are wrong. The official vignettes are worked examples: they demonstrate one
path through the specification layer without presenting the alternatives or their
consequences. That gap is what this tool is for.

## Out of scope

The following are deliberate non-goals, and requests for them will be declined:

- fitting models in the browser (webR, Shiny, any backend)
- engines other than Hmsc (GJAM, sjSDM, spOccupancy, boral, …)
- cross-model comparison or benchmarking
- diagnostic reporting, result packaging, or a full reproducible-workflow layer
- becoming an R package

These are the scope of **[JSDM Studio](https://github.com/gujiqi/JSDM_Studio)**, a
separate and more advanced project by Jiqi Gu in Otso Ovaskainen's group at Jyväskylä.
It is a multi-engine reproducible workflow environment with model-specific data checking,
parameter panels, standardized outputs, script export, ZIP packaging, cross-model
benchmarking and a desktop installer. Duplicating it would be redundant. The two projects
are complementary because their scopes differ: JSDM Studio operates the workflow, this
tutorial covers the decisions you make before you start it.

## What it produces

Seven R scripts, designed to be run in order and to hand files to each other:

| Script | Role |
|---|---|
| `setup` | package installation and session check |
| `S0` | simulate a dataset with known truth (optional, for validating the pipeline) |
| `S1` | define the unfitted Hmsc object — data contract, X, study design, random levels |
| `S2` | the long MCMC run |
| `S3` | convergence diagnostics and cross-validation — nothing downstream is valid until this passes |
| `S4` | variance partitioning, Beta/Gamma/Omega, model fit |
| `S5` | predictions and gradients |

The generated code is opinionated but explicit: it defaults to presence–absence probit, a
unit-level random effect and Hmsc's own priors, and says so at each point rather than
hiding it. Where a choice cannot be defaulted safely — custom priors, multiple imputation
— the emitted script calls `stop()` rather than letting Hmsc quietly substitute its own
defaults while your methods section claims otherwise.

## Running it

Download **`hmsc-studio.html`** and open it in any browser. No install, no server, no
internet: the runtime and fonts are embedded in the file. R is needed only to run the
scripts it writes, not to use the tutorial.

## Editing the source

`hmsc-studio.dc.html` is the source. It is a single self-contained component — markup,
logic class and prop metadata in one file — which opens directly in a browser alongside
`support.js`.

```
hmsc-studio.dc.html   source
support.js            runtime it loads
hmsc-studio.html      built single-file distributable
```

To rebuild the distributable after editing, inline `hmsc-studio.dc.html` and its one local
dependency (`support.js`) into a single document.

## Verification

Two kinds of claim are made in this interface, and they need different evidence.

**Sourced claims** — e.g. "Omega is assumed constant across environmental conditions";
"a1 does not affect the correlation structure of Omega, only its diagonal variances". These
are established in the literature, and the justification is a citation, not an experiment.
Every step in the tutorial carries a source reference, displayed in the interface next to
the guidance it supports. Four of the nineteen steps state explicitly that no citation
exists — that the advice is craft, judgement, or general practice rather than a published
result — and they say so rather than borrowing authority from an unrelated reference.
Precision varies: seven references are page-, equation- or figure-level, eight are section-
or chapter-level. Tightening the second group is open work.

**Consequence claims** — e.g. "if you put the latent factors at the site level, you will
not see set-level associations". These are falsifiable predictions about what happens when
a user follows the guidance, and a citation cannot establish them. The justification is a
property test: simulate data with a known property, follow the guidance, assert the
predicted outcome. `property_tests.R` implements four of these and specifies five more.
The oracle is the simulation truth.

**On testing against the vignettes.** The guidance here was assembled from the Hmsc
vignettes and book, so agreement with them confirms transcription, not correctness — the
equivalent of evaluating a model on its training data. Vignette comparisons are used as
regression tests, to catch breakage after changes, and are not evidence that the advice is
right. The valid oracles are configurations the vignettes do not contain, simulated data
with known parameters, and independent expert review.

### What has actually been checked

- **Code generation parses.** 203 generated scripts, spanning 29 distinct paths through
  the tutorial — every response type, both phylogeny modes, all four spatial methods, all
  four missing-data strategies, hurdle and stratified secondary models, conditional
  cross-validation, and the random-level orderings — parse without error under R 4.3.3.
  Parsing is not execution: it proves the emitted R is syntactically valid, not that it
  produces correct results on data.
- **The distributable is genuinely offline.** All ten bundled resources — the runtime,
  React, ReactDOM and seven font files — are embedded in `hmsc-studio.html`. It makes no
  network requests.
- **The S0 simulation is verified numerically.** Prevalence targeting is exact to ~0.002
  at n = 200,000, and the residual correlation it implies is the exact quantity S3 checks
  the fitted Omega against.

### Known limits, stated plainly

- The property tests have been written but not yet run at publication settings. No
  consequence claim in this interface should currently be treated as tested.
- The runtime estimate is a crude scaling from your dimensions, not a benchmark.
- The "~15 detections" floor for a rare species is a judgement call, not a published
  threshold, and is labelled as such in the app.
- Three cited works — Roberts et al. (2017), Hirzel et al. (2006), Vehtari et al. (2021) —
  have not been checked against source.
- No generated script has been executed end to end against real or simulated data.

## Reference

Ovaskainen, O. & Abrego, N. (2020). *Joint Species Distribution Modelling: With
Applications in R*. Cambridge University Press.

Tikhonov, G., Opedal, Ø. H., Abrego, N., Lehikoinen, A., de Jonge, M. M. J., Oksanen, J. &
Ovaskainen, O. (2020). Joint species distribution modelling with the R-package Hmsc.
*Methods in Ecology and Evolution* 11(3), 442–447.

Ovaskainen, O., Roy, D. B., Fox, R. & Anderson, B. J. (2016). Uncovering hidden spatial
structure in species communities with spatially explicit joint species distribution models.
*Methods in Ecology and Evolution* 7(4), 428–436.

## Author

Nicki Adle · MS student, Marine Biology and Ecology · University of Miami, Rosenstiel
School of Marine, Atmospheric and Earth Science · nxa1284@miami.edu

Built while learning HMSC for a thesis on residual interspecific association structure in
the Biscayne Bay shark community.

## Feedback

Corrections to the statistical guidance are the most valuable thing you can offer,
particularly where a claim is unsourced or a consequence claim is untested. Open an issue
or email directly. For anything you would rather raise privately, see
[SECURITY.md](./SECURITY.md).

## License

MIT — see [LICENSE](./LICENSE).
