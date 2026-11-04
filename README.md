# Delica L300 — repair, parts and camper build reference

Unofficial repair and parts reference for the **1991–92 Mitsubishi Delica / L300 Starwagon**
(P25W, 4D56 2.5L diesel, 4WD), plus the build notes for a 12V camper conversion.

Documentation for these vans is scattered, often Japanese-only, and the Australian parts
catalogues list the RWD Express far more readily than the 4WD Starwagon. This repo is an
attempt to write down what actually fits, what actually works, and what turned out to be
wrong.

**→ [`KNOWLEDGE.md`](KNOWLEDGE.md) is the index to everything.**

| | |
|---|---|
| Repair guides | [`src/content/guides/`](src/content/guides/) — 10 guides, 4WD-specific where it matters |
| 12V camper electrical | [`van-electrical/ELECTRICAL.md`](van-electrical/ELECTRICAL.md) |
| Live project state | [`HANDOVER.md`](HANDOVER.md) |

Built with Astro. Everything below is the framework boilerplate.

> **Note for contributors and agents:** this repository is public. Vehicle identity and
> credentials are kept out of it — see the warning at the top of `KNOWLEDGE.md`.

---

<!-- toc:start -->
<details open>
<summary><strong>Contents</strong></summary>

- [🚀 Project Structure](#-project-structure)
- [🧞 Commands](#-commands)
- [👀 Want to learn more?](#-want-to-learn-more)

</details>
<!-- toc:end -->


## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
