# friendly-color-selection

## Repo blurb (all repos)

Every repo gets a one-line GitHub description (the "About" text) in the style of quiet-water-finder:
*"Find public land beside ponds, streams and springs in the US, ranked for photographing aquatic insects"*.

- Start with a verb (Find, Track, Build, Turn...), then say what it does, then for whom or for what.
- One sentence, plain words, under about 120 characters, no trailing period, no repo name, no marketing fluff.
- The README's one-sentence line under the title is the same text, so the two never drift apart.
- When creating or changing a repo or app, write the blurb first, put it in the README, and tell the user
  the exact text to paste into the repo's About box (Claude's GitHub access cannot edit repo settings).

## README standard (all repos)

Every README in every repo uses these headings, in this order. A section that doesn't apply says `N/A`
(with a short reason if useful); never delete a heading. Use "Live" (not "Open") for any label that
links to a published page.

```
# <Name>
<One-sentence blurb, same text as the GitHub description (see "Repo blurb"): verb first, what it does, who or what it's for.>
## Live            <- the published URL, or "N/A: <why>"
## What it does    <- short bullets; for multi-project repos a table: Project | What it is | Live | Folder
## How to use
## Run locally     <- exact command, or "N/A"
## How it's built
## Deploy          <- e.g. GitHub Pages from `main`, or the Actions build
```

Every app folder gets its own README in this format. Put this same rule in each repo's `CLAUDE.md`.
