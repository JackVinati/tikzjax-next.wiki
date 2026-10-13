What happens between a `tikz` code block and the picture in your note. The reasoning behind each decision is written down in the repository, in [CONTRIBUTING.md](https://github.com/JackVinati/tikzjax-next/blob/main/CONTRIBUTING.md) and [internal/DECISIONS.md](https://github.com/JackVinati/tikzjax-next/blob/main/internal/DECISIONS.md).

```mermaid
flowchart LR
    A["tikz block"] --> C{"cached?"}
    C -- yes --> Z["SVG in<br/>the note"]
    C -- no --> E["TeX in a<br/>Web Worker"]
    E -- DVI --> F["dvi2html,<br/>sanitize"]
    F -- SVG --> G["cache"]
    G --> Z
    E -. "TeX error" .-> X["error card"]
```

Obsidian hands the plugin the text of each `tikz` block. The plugin takes out the `%!tikz` option lines, reads any preamble files the block uses, and hashes all of it together with the engine's id, the SVG pipeline's revision and the options that change the output. That hash is the cache key. If the key is in the memory cache, and no preamble file is configured, the stored SVG goes into the note before the code block processor returns, in the same frame as the text around it. A hit in IndexedDB, after a restart, takes a moment longer. Neither runs TeX. Theme, width and alignment are not part of the key, so changing them never recompiles anything.

A diagram that is not cached waits until it scrolls into view, then joins a queue. One diagram compiles at a time, in a Web Worker, so Obsidian stays responsive while TeX runs. If a diagram runs past its time limit (10 seconds on a desktop, 20 on a phone, unless you change it), its worker is stopped and started again, and only that diagram fails. A diagram on which TeX gives up, with a macro that never stops expanding or a hundred errors, does not wait for the limit: it fails at once, with TeX's own message.

When TeX has finished, its DVI output is turned into SVG with dvi2html, still in the worker. Back in the plugin, the SVG is sanitized (only what the engine itself emits is let through), its ids are made unique so two diagrams on a page cannot clash, and its black and white are marked as ink and paper so that CSS can follow your theme. The stored SVG never depends on the theme. Then it goes into the cache, in memory and in IndexedDB.

Nothing in this goes over the network. The engine, the TeX files and the fonts are all inside `main.js` and `styles.css`, and CI checks the source for anything that could make a request.

## The engine

The engine is TeX itself: e-TeX with a LaTeX format, compiled from its original Pascal source to WebAssembly by web2js, the way TikZJax does it. The people who made that possible are named in the README's [credits](https://github.com/JackVinati/tikzjax-next#credits). Three small change files of my own go on top: one adds `\ifincsname`, which LaTeX's `~` and its current UTF-8 support need; one makes LaTeX's check for a file answer no when the file is not there; and one closes TeX's files properly when a fatal error ends the run, so that its message and any page it finished are kept. Since 0.2.0 the engine has no asyncify, and its build is pinned to WebAssembly 1.0, which a test checks. The TeX packages are TeX Live 2023's, as Ubuntu 24.04 ships them.

Loading LaTeX and TikZ from scratch for every diagram would be slow, so the engine starts from a memory image instead: TeX's whole memory, saved once LaTeX, the standalone class, TikZ and xcolor are loaded. It is 156 MiB, mostly zeros. Since 0.2.0 only the parts that hold anything, about 22 MiB, go into `main.js`, compressed. Starting the engine means unpacking them, which takes about 160 ms on my desktop (measured in Node, where 0.1.5, which unpacked the whole image, took about 530 ms), and happens on the first diagram that is not in the cache. Before each diagram, TeX's memory is set up again from those parts, in about 5 ms. An idle engine is stopped after five minutes on a desktop, and after 30 seconds, or as soon as you switch away from Obsidian, on a phone, so that it gives its memory back.

The engine is built in a Docker container from pinned upstream commits, and the build is reproducible: the same inputs give the same bytes, and CI rebuilds it to check. The result, about 8.5 MiB with the WebAssembly, the memory image, 247 TeX files and 152 fonts, is committed to the repository, so building the plugin itself needs neither Docker nor the fifteen minutes the engine takes:

```sh
npm ci
npm run build
```

## Where things are in the code

| Path | What is there |
| --- | --- |
| `src/block/` | One diagram's life: a small state machine, the placeholder, mounting, error cards |
| `src/cache/` | The cache key, and the cache in memory, in IndexedDB, and the original TikZJax plugin's cache, read but never changed |
| `src/queue/` | The render queue |
| `src/engine/worker-host.ts` | Starting, feeding, timing and restarting the worker |
| `engine-src/` | The worker: TeX's host, its in-memory file system, dvi2html |
| `src/svg/` | The SVG pipeline: sanitize, ids, optimisation, colours |
| `src/source/`, `src/preamble/` | Option lines, the pre-flight check, preamble files |
| `engine-build/` | Building the engine itself |

[CONTRIBUTING.md](https://github.com/JackVinati/tikzjax-next/blob/main/CONTRIBUTING.md) lists the checks CI runs and the rules a change has to keep: no network requests, the community store's rules, Obsidian 1.7.2 as the floor, nothing iOS Safari cannot parse, and reproducible output. If you want to work on something, say so in [Discussions](https://github.com/JackVinati/tikzjax-next/discussions) or on the issue first, so we do not both do it.
