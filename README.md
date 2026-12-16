# Learn Refactoring

An Indonesian-language website: Merapikan kode dengan aman. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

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
| `getting-started/` | Apa Itu Refactoring, Tes Karakterisasi sebagai Jaring Pengaman |
| `smells/` | Mengenali Code Smell, Nama yang Jelas dan Komentar yang Berguna, Primitive Obsession |
| `functions/` | Extract Function, Menyederhanakan Kondisi Bersarang, Dari Loop Panjang ke Pipeline |
| `structure/` | Menghapus Duplikasi dengan Hati-hati, Merapikan Data dan Parameter, Memisahkan Logika dari I/O |
| `legacy/` | Mengubah Kode Lama dalam Langkah Kecil, Menghapus Kode Mati dengan Aman |
| `agent/` | Menyerahkan Refactor ke AI Agent, Meninjau Diff Refactor dari Agent |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-refactoring`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-refactoring/`.
