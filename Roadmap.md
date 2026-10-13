This is the order I plan to work in. There are no dates. Every version goes through the community store's review again, so I would rather put out fewer, bigger releases than many small ones, and each comes out when it is done. The order can change if something turns out to matter more, and you can help decide that: see the end of the page.

<div align="center">

![Four steps in a row: 0.2.0, faster TeX, released on 13 October 2026; 0.2.x, shorter waits for new diagrams, prototypes under way; 0.3.0, TeX Live 2026, planned; then features one by one](images/roadmap-0.2.0-released.svg)

</div>

## 0.2.0: faster TeX (released 13 October 2026)

0.2.0 is about the time a new diagram takes. Cached diagrams cost nothing, so this is the wait you see whenever a diagram is new, and on a phone it is the wait that matters. On 0.1.5, nearly all of the engine's work on a diagram that loads packages was TeX itself, running in WebAssembly: about 97% in a CPU profile of four test diagrams on my desktop. The first diagram that was not cached also waited about half a second, once, for the engine to start.

0.2.0 rebuilt the engine:

- Without asyncify. Asyncify is a transform that lets WebAssembly pause while JavaScript fetches something. The engine used it to load TeX files one at a time; by 0.1.5 every file was already in memory and only TeX's jump out on a fatal error still used it, but the 11,333 checks it added ran all the time. Taking them out is most of the gain, and it also made `tex.wasm` about a third smaller (526 KB to 356 KB).
- Pinned to WebAssembly 1.0, the original feature set, so it runs in the same WebViews as before, iOS 14.5's among them. I tried the newer features as well: for this engine they produced the same code and no measurable difference.
- With a larger hash table inside TeX, so that finding a macro name takes shorter searches. That saves a few percent.
- With a lighter memory reset. TeX's starting memory image is 156 MiB, mostly zeros. 0.2.0 ships, unpacks and copies only the parts that hold anything, about 22 MiB, so setting up TeX's memory before each diagram takes about 5 ms, where it took about 29. For a small diagram, those 29 ms were close to what TeX itself took.
- With a cheaper start, for the same reason: on my desktop the engine starts about three times as fast.

A rebuilt engine also fixed three things that could not be fixed without one. `~` no longer raises errors and prints a stray `˜`, because the engine has `\ifincsname`; with it, LaTeX also loads its current UTF-8 support, so accented letters work in node, coordinate and style names. LaTeX's check for whether a file exists no longer answers yes for files that are not there (`\filesize`), so a diagram that loads a package the engine does not have is drawn without it, with LaTeX's ``File `x.sty' not found`` on it. And a fatal TeX error ends the run straight away with TeX's own message, instead of waiting for the time limit.

The diagnostics view now shows where each diagram's time goes: waiting, engine start, memory reset, TeX, DVI to SVG and the SVG pipeline. That is how I will measure the speed on a phone rather than guess it from my desktop.

<div align="center">

![Paired bars for 26 test diagrams, slowest first, grey for 0.1.5 and blue for 0.2.0; in every row the blue bar is 37% to 48% shorter](images/tex-time-0.2.0-final.svg)

</div>

I ran 0.2.0 and 0.1.5 side by side in Node 22 on my Windows desktop, not inside Obsidian, over the 26 test diagrams 0.1.5 was released with, best of 5 runs each. TeX's time went from 4,612 ms to 2,539 ms, 45% less, and each diagram took between 37% and 48% less. A second run of the whole benchmark gave 45% again. The 11 test diagrams added since are left out, because 0.1.5 cannot finish some of them. 24 of the 26 came out byte for byte the same as on 0.1.5; the other two, `mathfrak` and `mathscr`, cannot be drawn as SVG by either engine (see [[Status]]). Desktop Obsidian runs V8 as well, so I expect about the same there. Before the release this page showed the first build of the engine, with only asyncify taken out and plain WebAssembly, at 42% less; these are the figures for 0.2.0 as released.

| On the same desktop | 0.1.5 | 0.2.0 |
| --- | ---: | ---: |
| Engine start | 528&nbsp;ms | 161&nbsp;ms |
| A small diagram, compiled in the engine worker once it is running | 61&nbsp;ms | 27&nbsp;ms |
| Setting up TeX's memory before each diagram, timed on its own | about&nbsp;29&nbsp;ms | about&nbsp;5&nbsp;ms |
| Memory buffers held once started | 157.5&nbsp;MiB | 23.5&nbsp;MiB |
| Peak memory of the whole test process over five diagrams | 703&nbsp;MiB | 168&nbsp;MiB |

The memory setup was timed on its own, in three processes per version. The other rows are medians of seven fresh processes, each starting the plugin's engine worker and compiling five diagrams. The small diagram's time is the worker's own (memory reset, TeX, DVI to SVG); waiting in the queue and the SVG pipeline come on top.

**Nothing has been timed on an iPhone yet.** Obsidian on iOS runs on a different JavaScript engine (JavaScriptCore, not V8), so these figures do not carry over. 0.2.0 loads and renders on my iPhone and feels a bit faster there.

<details>
<summary>The numbers in the chart</summary>

| Diagram | 0.1.5 (ms) | 0.2.0 (ms) | Change |
| --- | ---: | ---: | ---: |
| feynhand | 768 | 399 | −48% |
| circuitikz | 652 | 349 | −46% |
| pgfplots-axis | 622 | 335 | −46% |
| pgfplots-fillbetween | 613 | 332 | −46% |
| forest | 566 | 312 | −45% |
| siunitx | 251 | 143 | −43% |
| tikz-cd | 208 | 118 | −44% |
| chemfig | 128 | 71 | −45% |
| mathtools | 89 | 53 | −40% |
| arrows-meta | 81 | 46 | −43% |
| patterns | 79 | 47 | −41% |
| ts1-currency | 48 | 30 | −39% |
| ts1-symbols | 44 | 26 | −41% |
| dieresis | 43 | 24 | −43% |
| ts1-small-caps | 42 | 25 | −39% |
| shading | 41 | 24 | −41% |
| xparse | 38 | 23 | −38% |
| l-stroke | 37 | 22 | −40% |
| rule-frac | 36 | 22 | −39% |
| mathfrak | 35 | 21 | −40% |
| mathscr | 35 | 21 | −39% |
| expl3 | 34 | 21 | −38% |
| basic | 33 | 20 | −41% |
| white-fill | 32 | 19 | −40% |
| omega-otimes | 30 | 19 | −38% |
| broken | 26 | 16 | −37% |
| **All 26** | **4,612** | **2,539** | **−45%** |

TeX's time only. The changes were computed from the unrounded times, so they can differ by a point from what the rounded milliseconds give.

</details>

After updating to 0.2.0, each diagram compiles once more the first time it is shown, as after every engine change. Diagrams that rendered before come out the same, byte for byte, apart from the fixes above.

## 0.2.x: shorter waits for new diagrams (prototypes under way)

On my desktop, TeX in 0.2.0 takes a little over half the time it took in 0.1.5. On my iPhone it feels a bit faster, but I have not timed it, and the phone is where the wait for a new diagram matters most. I have started three prototypes: a snapshot of the preamble, a cheaper engine start, and a second engine on the desktop. Nothing is decided yet. What 0.2.x brings, and in which release, depends on what they measure, on the phone above all, and I will give figures once I have them.

### A snapshot of the preamble

In a diagram that loads packages, much of TeX's time goes into loading them before the picture starts. A note often has several diagrams with the same preamble, and today each one loads it from scratch.

<div align="center">

![Stacked bars for the 15 test diagrams that load packages or libraries, slowest first; the preamble part runs from almost nothing to more than three quarters of a bar](images/preamble-time.svg)

</div>

To measure it I ran each of these diagrams twice on the first build of the 0.2.0 engine, the one with only asyncify taken out: as written, and with the same preamble but a one-line picture. The blue part is the second run less the same one-line picture with no packages at all (16 ms), so it is the preamble alone; the grey part is everything else. It is an earlier build and a separate run, so the totals differ from the chart above by up to about 10 ms. On 0.1.5 every share is within 5 points of these, so taking asyncify out sped up both parts alike.

For the two pgfplots test diagrams the preamble is about 55% of TeX time, about 180 of the 340 ms each one took. For circuitikz it is 64%, for siunitx 78%. The idea is to load a given preamble once, keep a snapshot of TeX's state at that point, and start every later diagram with the same preamble from it; the prototype is checking whether that holds up. That can save up to the blue part of each bar, less whatever restoring a snapshot costs, which I have not measured yet. It goes in only if it changes nothing a diagram renders to. TeX keeps state that points at files on the JavaScript side, error messages have to keep pointing at the right line, and on a phone the snapshots would compete for storage with the diagram cache.

<details>
<summary>The numbers, on both engines</summary>

| Diagram | 0.1.5 total (ms) | preamble (ms) | share | first 0.2.0 build total (ms) | preamble (ms) | share |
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

The one-line picture with no packages took 25.6 ms on 0.1.5 and 15.9 ms on the first 0.2.0 build. Best of 3 runs. Shares are computed from the unrounded times.

</details>

### A cheaper engine start on the phone

On a phone the engine is stopped after 30 seconds without a diagram, or as soon as you switch away from Obsidian, so that it gives its memory back. So it starts much more often than on a desktop, and every start is a wait in front of the next new diagram. 0.2.0 made the start about three times as fast on my desktop. How long it takes on an iPhone I will read off the diagnostics view, and this prototype is about bringing that down further.

### A second engine on the desktop

Today there is one engine, and diagrams compile one after another, because each engine needs its own copy of TeX's memory. 0.2.0's engine holds far less once it has started (23.5 MiB of buffers where 0.1.5's held 157.5 MiB, on my desktop), so a second engine running at the same time on a desktop could now make sense. On a phone it will probably stay at one.

## 0.3.0: TeX Live 2026 (planned)

The packages inside the engine are TeX Live 2023's. TeX Live 2026 brings pgf 3.1.12, pgfplots 1.18.3, circuitikz 1.8.7, chemfig 1.82 and siunitx 3.6.4. In a diagram that means new circuitikz components, chemfig's `\hreac`, and three years of fixes.

`main.js` should also shrink, from about 12.2 MB to about 8.3 MB, because the newer LaTeX's memory image compresses to half the size. That is an estimate from a test build, not a release. TeX itself will not get faster. In my tests, on the engine before 0.2.0, the total was a few percent slower, and small diagrams were 10 to 20 ms slower each. The larger hash table from 0.2.0 wins back most of the total, but not the cost on small diagrams.

It had to wait for 0.2.0. pgf 3.1.12 checks whether files exist through LaTeX's `\IfFileExists`, which needs the `\filesize` fix that 0.2.0 made; without it, `arrows.meta` silently fails to load. In the test build, with that fix simulated, 20 of the 21 test diagrams that existed then came out identical, and one, a circuitikz resistor, moved slightly. I will look at every difference before it ships, and the TeX Live snapshot will be pinned to a date so that the build stays reproducible.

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
