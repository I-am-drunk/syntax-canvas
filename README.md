<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syntax-platform/syntax/next/public/assets/syntax-pixel-banner-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/syntax-platform/syntax/next/public/assets/syntax-pixel-banner-light.png" />
    <img alt="Syntax Canvas" src="https://raw.githubusercontent.com/syntax-platform/syntax/next/public/assets/syntax-pixel-banner-light.png" width="100%" />
  </picture>
</p>

<h1 align="center">Syntax Canvas</h1>

<p align="center">A fork of Doop that was used to make Syntax courses. Retired on 2026-12-11.</p>

> [!IMPORTANT]
> **This repository is retired.** Syntax decided on 2026-12-11 to write its own course editor inside the [Syntax repository](https://github.com/syntax-platform/syntax) instead of building on this fork. Nothing in Syntax uses this repository any more. It is kept for its history and will be archived.

## What Is Here

A fork of [Doop](https://github.com/doop-design/doop), an open-source design canvas, with a few Syntax changes made on 2026-12-10 and 2026-12-11:

- A course is a canvas, and its pages are frames drawn by the Syntax course renderer.
- Canvas opens what Syntax asked for when it opened it.
- Sign in uses Syntax's Clerk application.

Everything else is Doop's own code. Doop's original README, with its install and build steps, is in the history of this file.

## License

AGPL-3.0, inherited from Doop. See [`LICENSE`](LICENSE). Contributions were under Doop's [`CLA.md`](CLA.md).
