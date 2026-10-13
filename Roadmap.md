This is the order I plan to work in. There are no dates. Every version goes through the community store's review again, so I would rather put out fewer, bigger releases than many small ones, and each comes out when it is done. The order can change if something turns out to matter more, and you can help decide that: see the end of the page.

![Four steps in a row: 0.2.0, faster TeX, in progress; 0.2.x, skip the preamble; 0.3.0, TeX Live 2026; then features one by one](images/roadmap.svg)

## 0.2.0: faster TeX (in progress)

For a diagram that loads packages, nearly all of the engine's work is TeX itself, running in WebAssembly: about 97% in a CPU profile of four test diagrams on my desktop. The first diagram that is not cached also waits about 0.6 s, once, for the engine to start. Cached diagrams cost nothing, so this is the wait you see whenever a diagram is new, and on a phone it is the wait that matters.

0.2.0 rebuilds the engine:

- Without asyncify. Asyncify is a transform that lets WebAssembly pause while JavaScript fetches something. The engine used it to load TeX files one at a time; now that every file is already in memory, nothing pauses any more, but the 11,333 checks it added still run all the time. Taking them out is most of the gain, and it also makes `tex.wasm` about a third smaller (526 KB to 356 KB).
- Pinned to plain WebAssembly, the original feature set, so it keeps running on the older iPhones that Obsidian 1.7.2 supports. I tried the newer features as well: for this engine they produced the same code and no measurable difference.
- With a larger hash table inside TeX, worth a few percent (about 3 to 4% with today's packages).
- Resetting TeX's memory between diagrams copies only the parts of the 156 MiB memory image that hold anything, about 22 MiB: 4.9 ms instead of 27.1 ms per diagram. For a small diagram that is close to what TeX itself takes.
- Starting the engine should get cheaper too. I have not settled how yet.

A rebuilt engine also fixes three things that cannot be fixed without one. `~` stops raising errors and printing a stray `˜`, because the engine gets `\ifincsname`. LaTeX's check for whether a file exists stops answering yes for files that are not there (`\filesize`). And a fatal TeX error ends the run straight away with TeX's own message, instead of waiting for the time limit; once the file check is fixed, a missing package is one of those.

The diagnostics view will also show more detailed timings, so that the speed can be measured on a phone rather than guessed from my desktop.

![Paired bars for 26 test diagrams, slowest first; in every row the 0.2.0 bar is a third to almost half shorter than the 0.1.5 bar](images/tex-time-0.2.0.svg)

This is the first build of the 0.2.0 engine, with only the first two changes above: asyncify taken out, plain WebAssembly. The hash table and the lighter memory reset come on top. I ran it and 0.1.5 side by side in Node 22 on my Windows desktop, not inside Obsidian, over the 26 test diagrams, best of 3 runs each. Every diagram took 33 to 45% less TeX time, 42% less in total. 24 of the 26 came out byte for byte the same as on 0.1.5; the other two, `mathfrak` and `mathscr`, cannot be drawn as SVG by either engine (see [[Status]]). Desktop Obsidian runs V8 as well, so I expect about the same there.

**Nothing has been measured on an iPhone yet.** Obsidian on iOS runs on a different JavaScript engine (JavaScriptCore, not V8), so the gain there could be larger or smaller, and I will not know until 0.2.0 runs on one. The final 0.2.0 numbers will replace these when it ships.

<details>
<summary>The numbers in the chart</summary>

| Diagram | 0.1.5 (ms) | 0.2.0 build (ms) | Change |
| --- | ---: | ---: | ---: |
| feynhand | 752 | 417 | −44% |
| circuitikz | 657 | 358 | −45% |
| pgfplots-axis | 615 | 352 | −43% |
| pgfplots-fillbetween | 609 | 350 | −43% |
| forest | 567 | 331 | −42% |
| siunitx | 247 | 150 | −39% |
| tikz-cd | 207 | 123 | −41% |
| chemfig | 126 | 72 | −43% |
| mathtools | 86 | 55 | −36% |
| patterns | 82 | 46 | −43% |
| arrows-meta | 80 | 48 | −40% |
| ts1-currency | 48 | 30 | −38% |
| ts1-symbols | 45 | 26 | −42% |
| dieresis | 42 | 25 | −41% |
| ts1-small-caps | 41 | 26 | −38% |
| shading | 40 | 25 | −37% |
| rule-frac | 37 | 22 | −42% |
| xparse | 37 | 24 | −36% |
| l-stroke | 35 | 22 | −38% |
| mathfrak | 34 | 23 | −33% |
| mathscr | 34 | 22 | −36% |
| basic | 32 | 20 | −37% |
| expl3 | 32 | 20 | −37% |
| white-fill | 31 | 20 | −36% |
| omega-otimes | 30 | 18 | −39% |
| broken | 26 | 17 | −36% |
| **All 26** | **4,572** | **2,641** | **−42%** |

The totals and percentages were computed from the unrounded times, so they can differ slightly from what the rounded milliseconds add up to.

</details>

After updating to 0.2.0, each diagram compiles once more the first time it is shown, as after every engine change, and should come out the same as before.

## 0.2.x: skip the preamble (idea, prototype first)

In a diagram that loads packages, much of TeX's time goes into loading them before the picture starts. A note often has several diagrams with the same preamble, and today each one loads it from scratch.

![Stacked bars for the 15 test diagrams that load packages or libraries, slowest first; the preamble part runs from almost nothing to more than three quarters of a bar](images/preamble-time.svg)

To measure it I ran each of these diagrams twice on the first 0.2.0 build: as written, and with the same preamble but a one-line picture. The blue part is the second run less the same one-line picture with no packages at all (16 ms), so it is the preamble alone; the grey part is everything else. It was a separate run from the chart above, so the totals differ from it by a few milliseconds. On 0.1.5 every share is within 5 points of these, so taking asyncify out speeds up both parts alike.

For the two pgfplots test diagrams the preamble is about 55% of TeX time, about 180 of the 340 ms each one takes. For circuitikz it is 64%, for siunitx 78%. The idea is to load a given preamble once, keep a snapshot of TeX's state at that point, and start every later diagram with the same preamble from the snapshot. That would save up to the blue part of each bar, less whatever restoring a snapshot costs, which I have not measured. It stays an idea until a prototype shows it works without changing anything a diagram renders to. TeX keeps state that points at files on the JavaScript side, error messages have to keep pointing at the right line, and on a phone the snapshots would compete for storage with the diagram cache.

<details>
<summary>The numbers, on both engines</summary>

| Diagram | 0.1.5 total (ms) | preamble (ms) | share | 0.2.0 build total (ms) | preamble (ms) | share |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| feynhand | 771 | 202 | 26% | 400 | 110 | 27% |
| circuitikz | 655 | 418 | 64% | 353 | 225 | 64% |
| pgfplots-axis | 616 | 336 | 55% | 338 | 182 | 54% |
| pgfplots-fillbetween | 605 | 351 | 58% | 340 | 186 | 55% |
| forest | 557 | 275 | 49% | 322 | 156 | 49% |
| siunitx | 249 | 198 | 79% | 144 | 113 | 78% |
| tikz-cd | 204 | 84 | 41% | 115 | 44 | 38% |
| chemfig | 124 | 51 | 41% | 71 | 29 | 42% |
| mathtools | 90 | 59 | 65% | 53 | 33 | 63% |
| patterns | 80 | 49 | 61% | 46 | 26 | 56% |
| arrows-meta | 80 | 40 | 51% | 46 | 22 | 48% |
| xparse | 37 | 8 | 20% | 23 | 3 | 15% |
| mathfrak | 34 | 3 | 8% | 21 | 2 | 10% |
| mathscr | 35 | 3 | 8% | 21 | 1 | 6% |
| expl3 | 33 | 3 | 10% | 21 | 2 | 8% |

The one-line picture with no packages took 25.6 ms on 0.1.5 and 15.9 ms on the 0.2.0 build. Shares are computed from the unrounded times.

</details>

The other half of 0.2.x is running more than one engine at a time. Today there is one, and diagrams compile one after another, because each engine holds its own copy of TeX's 156 MiB memory. With 0.2.0's lighter memory reset, a second engine on a desktop could start to make sense. On a phone it will probably stay at one.

## 0.3.0: TeX Live 2026 (planned)

The packages inside the engine are TeX Live 2023's. TeX Live 2026 brings pgf 3.1.12, pgfplots 1.18.3, circuitikz 1.8.7, chemfig 1.82 and siunitx 3.6.4. In a diagram that means new circuitikz components, chemfig's `\hreac`, and three years of fixes.

`main.js` should also shrink, from about 12.3 MB to about 8.3 MB, because the newer LaTeX's memory image compresses to half the size. That is an estimate from a test build, not a release. TeX itself will not get faster. In my tests the total was a few percent slower, and small diagrams were 10 to 20 ms slower each. The larger hash table from 0.2.0 wins back most of the total, but not the cost on small diagrams.

It has to come after 0.2.0. pgf 3.1.12 checks whether files exist through LaTeX's `\IfFileExists`, which needs the `\filesize` fix; without it, `arrows.meta` silently fails to load. In the test build, with that fix simulated, 20 of the 21 test diagrams that existed then came out identical, and one, a circuitikz resistor, moved slightly. I will look at every difference before it ships, and the TeX Live snapshot will be pinned to a date so that the build stays reproducible.

## After that, one at a time

| Feature | State | What it would do |
| --- | --- | --- |
| <code>!&#91;&#91;file.tex&#93;&#93;</code> embeds | planned | Keep a diagram in its own `.tex` file and embed it in any note, rendered in place, in Reading view and Live Preview. Asked for in [issue #1](https://github.com/JackVinati/tikzjax-next/issues/1), where one question is still open: whether the files are whole LaTeX documents or bare `tikzpicture`s. |
| `.sty` and data files from the vault | idea | `\usepackage{mystyle}` would find `mystyle.sty` in the vault, and pgfplots could plot a `.csv` file from it. Support for your own packages is the oldest open request on the original plugin, and the simplest way to use a package that is not bundled. |
| Copy as PNG | idea | A command next to Copy as SVG, for the places where an SVG cannot be pasted. |
| Syntax highlighting | idea | TeX highlighting for `tikz` blocks in Source mode, and in Live Preview while the cursor is inside the block. Today the code shows without any. |
| CJK and other Unicode labels | under review | Chinese, Japanese or Korean text in a label, which an 8-bit TeX cannot typeset, and Greek or Cyrillic, which this engine's format is not set up for. An outside contributor has opened [a pull request](https://github.com/JackVinati/tikzjax-next/pull/2) that draws such labels in SVG instead. It goes in if the review gets it there. |

Also up for votes, though not on this list: more bundled packages, `\mathfrak` and `\mathscr`, and rendering every diagram in the vault at once.

## What would you like?

If something here matters to you, or something you need is missing, say so in [Discussions → Ideas](https://github.com/JackVinati/tikzjax-next/discussions/categories/ideas). If the idea is already there, give it a thumbs-up: that is what I look at when I pick the next thing.
