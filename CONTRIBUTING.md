# Contributing

Thanks for your interest. This repo is **documentation**, not running code, so contributions are about *accuracy* and *clarity* — not features or PRs full of code.

## What's most useful

**1. Documented contradictions.**
If a claim in any layer's README conflicts with a primary source (Peak Ji's blog, the Lance Martin × Peak Ji webinar, the E2B case study, or the leaked `manus_20250310` system prompt — see [`references/sources.md`](./references/sources.md)), open an issue. Include:

- The specific file and line (e.g. `layers/03-sub-agent-pool/README.md:142`).
- The exact claim that is wrong.
- A link to the primary source that contradicts it, with a relevant quote.

**2. New primary sources.**
If Peak Ji, another Manus engineer, or an official Manus channel publishes new technical detail, open an issue linking to it. We'll fold it into the relevant layer.

**3. Better Open-Source Toolkit entries.**
Each layer's README has an "Open-Source Toolkit" section listing libraries you'd actually wire together to build that layer. If a listed library is outdated, abandoned, or has been superseded by something better suited to the layer's job, open a PR.

**4. Clarity improvements.**
If a section is hard to follow, ambiguous, or buries the lede, a PR that fixes it is welcome. Keep the tone of the surrounding text — direct, opinionated, no fluff.

## What's not in scope

- **Speculation as fact.** Where a claim isn't documented in a primary source, the README flags it as **inferred**. Don't promote inferences to documented facts without a citation.
- **Stylistic rewrites.** Personal voice preferences aren't a reason to rewrite a section.
- **Adding new layers.** The 9-layer split mirrors the architecture; new layers need a strong source-backed argument.
- **Code implementations.** If you build something based on this, that's great — but it lives in your repo, not this one. We're happy to link.

## How to file an issue

Title format: `[layer] short description`

Examples:
- `[03-sub-agent-pool] Wide Research agent count contradicts E2B post`
- `[06-tool-execution-layer] browser-use no longer wraps Playwright directly`
- `[references] Add new Lance Martin interview from 2026-01`

## How to open a PR

1. Fork, branch from `main`.
2. Make the smallest possible change that addresses the issue.
3. If you're correcting a sourced claim, cite the source in the commit message and in the PR description.
4. Don't bundle unrelated changes.

## License

By contributing, you agree your changes are licensed under [CC BY 4.0](./LICENSE), the same license as the rest of the repo.
