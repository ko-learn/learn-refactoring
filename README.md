# Learn Refactoring

An English-language website: Merapikan kode dengan aman. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-refactoring/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-refactoring/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | What Is Refactoring, Characterization Tests as a Safety Net |
| `smells/` | Recognizing Code Smells, Clear Names and Useful Comments, Primitive Obsession |
| `functions/` | Extract Function, Simplifying Nested Conditions, From Long Loops to Pipelines |
| `structure/` | Removing Duplication Carefully, Tidying Data and Parameters, Separating Logic from I/O |
| `legacy/` | Changing Old Code in Small Steps, Deleting Dead Code Safely |
| `agent/` | Handing a Refactor to an AI Agent, Reviewing Refactor Diffs from an Agent |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-refactoring`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-refactoring/`.
