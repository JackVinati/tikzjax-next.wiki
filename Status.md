The current version is **0.2.0**, released on 13 October 2026, with a rebuilt TeX engine. What changed in it, and in every release before it, is in the [changelog](https://github.com/JackVinati/tikzjax-next/blob/main/CHANGELOG.md).

<div align="center">

![A timeline from 1 September to 13 October 2026: four dots in the first two days, then one dot on 12 October and two on 13 October](images/release-timeline-0.2.0.svg)

</div>

The first four releases came out within two days of each other. 0.1.1 to 0.1.3 were about getting the plugin to load and install on iPhone and to build cleanly for the community store. I submitted it to the store on 1 September, and 0.1.3 passed the store's automated review. Then there was no release for six weeks. 0.1.4 and 0.1.5 are the first rounds of fixes since. 0.2.0 came out the same day as 0.1.5 and rebuilds the TeX engine: on my desktop, TeX now takes a little over half the time it took in 0.1.5. The figures, and what comes next, are on the [[Roadmap]].

## Where it runs

| Platform | State |
| --- | --- |
| Desktop | Works on Windows, which is what I use. macOS and Linux run the same code, and a report from either is welcome. |
| iPhone and iPad | Works: the engine compiles and diagrams render on the device, as checked on an iPhone (below). It is slower than on a desktop, and the first diagram that is not in the cache is the slowest, because it starts the engine. |
| Android | Not tried yet. A report either way is welcome, in [Q&A](https://github.com/JackVinati/tikzjax-next/discussions/categories/q-a) or as an issue. |
| Obsidian | 1.7.2 or later, on every platform. |

On an iPhone I have checked that 0.2.0 loads and renders and that Settings opens, and with 0.1.5 that switching away from the app halfway through a compile works: the diagram finishes when you come back, instead of failing with a timeout. The iPad runs the same build; I have not checked it separately. 0.2.0 feels a bit faster on the phone, but I have not timed it there yet, so every figure on the [[Roadmap]] is from my desktop. I have not yet tried it under load: a note with twenty diagrams that are not cached yet, or exporting a PDF on the phone. If something gives out on a phone, it is probably one of those, and an issue with the device and the iOS version helps more than anything else. The [README](https://github.com/JackVinati/tikzjax-next#questions) explains how to get the console output from an iPhone with Safari on a Mac.

## What it can draw

The engine is e-TeX with a LaTeX format, built from TeX Live 2023 (the packages in Ubuntu 24.04): pgf/TikZ 3.1.10, pgfplots 1.18.1, circuitikz 1.6.6, chemfig 1.66, siunitx 3.3.10, tikz-cd, forest, mathtools, xparse and the expl3 layer, with about a hundred TikZ and pgfplots libraries. The full list is in the README, under [What is bundled](https://github.com/JackVinati/tikzjax-next#what-is-bundled). Accented letters work as typed (most of them, Łódź and Grüße included), and so do `°` `×` `±` `µ` `→` `£` `€` `©` `®` and siunitx's units. Since 0.2.0, `~` is a non-breaking space, as in LaTeX. Accented letters now also work where LaTeX makes a name of them (node, coordinate and style names, `\label` keys), and `pgfplotstable` loads.

## What does not work yet

| What | Why | When |
| --- | --- | --- |
| `\mathfrak`, `\mathscr` | TeX compiles them, and then the diagram fails: the converter that turns TeX's output into SVG has a fixed font table, without the Euler or rsfs fonts. | No plan yet; in the Ideas thread for votes |
| The `patterns` library | Draws nothing. The driver writes a reference to the pattern but not the pattern itself. | No plan yet |
| chemfig's `\schemestart` | Loses its bonds. They are already missing in TeX's output, before any JavaScript runs. | No plan yet |
| `tikz-feynman`, `contourlua`, `external` | Need LuaTeX, or need to run other programs, and this engine can do neither. `tikz-feynhand` is bundled and works instead of `tikz-feynman`. | Not possible with this engine |
| CJK, Greek, Cyrillic, IPA and emoji in text | CJK cannot be typeset by this 8-bit TeX at all. Greek, Cyrillic, IPA and emoji are not set up in its LaTeX format, so TeX leaves them out with an error. Greek letters in math (`$\alpha$`) work as usual. | If [pull request #2](https://github.com/JackVinati/tikzjax-next/pull/2) lands; it is under review |
| `¥` `¢` `‰` `½` `№`, `\textcircled` | They come from a text font the SVG converter cannot draw, and the diagram fails. The pre-flight check warns about the typed ones. | No plan yet |
| `Ł` and `ł` in typewriter type | Show a `␣` where the stroke should be, because that font has one in its place. | No plan yet |
| Finalize, on a block with `%%` in the TeX | Obsidian ends a `%%` comment at the next `%%`, so after finalizing, the rest of that diagram's TeX shows as text in Reading view, and the rest of the note ends up inside a code block. Un-finalize gives the source back. | Open |
| Obsidian Sync Standard | Does not sync `main.js`: it is about 12.2 MB, and that plan syncs files up to 5 MB. Installing the plugin on each device from the community browser works. | Smaller in 0.3.0, still over 5 MB |
| Obsidian Publish | Publish runs no community plugins. Finalize the note, or save the diagram as an SVG, and it publishes as ordinary content. | Not possible from a plugin |

Most of `main.js` is the TeX engine, so its size hardly moves from one release to the next: 0.2.0's is about 12.2 MB, a little less than 0.1.5's. It should shrink with TeX Live 2026 in 0.3.0, to about 8.3 MB by an estimate from a test build, still above the Sync Standard limit.

<div align="center">

![Three horizontal bars: about 12.3 MB for 0.1.0 to 0.1.5, about 12.2 MB for 0.2.0, and a dashed outline of about 8.3 MB for 0.3.0; a line at 5 MB crosses all three](images/main-js-size-0.2.0.svg)

</div>

## How it is tested and released

Every push to main and every pull request runs the same checks, and so does every release: over 1,100 unit tests, the community store's lint rules, type checks with two versions of TypeScript, a check that the code makes no network requests, and all 37 TeX test diagrams run through the real engine, each of which has to come out byte for byte as recorded. The build also refuses any syntax that older iOS Safari cannot parse. That one matters: in 0.1.0, a single regular expression that Safari before 16.4 rejects was enough to stop the whole plugin from loading on those iPhones. For the same reason, a test checks that the engine uses nothing newer than WebAssembly 1.0.

Releases are reproducible. Building the tagged commit on any machine gives the same `main.js`, byte for byte, and the community store checks exactly that. The release workflow runs all of CI again on the tag, publishes the files with build provenance attestations, and puts that version's changelog section at the top of the release notes. The TeX engine is built in a container from pinned upstream sources, and CI rebuilds it and compares it with the copy in the repository.

What is not automated is a real phone. The checks on an iPhone are done by hand, and the ones listed above under "Where it runs" are still to do.
