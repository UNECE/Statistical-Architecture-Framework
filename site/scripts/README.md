# `site/scripts/`

This folder has one script, `split-framework.py`. It builds the Framework chapter pages of the website from the single source document `docs/SAF Framework.md`.

- [Purpose](#purpose)
- [How it runs](#how-it-runs)
- [Inputs and outputs](#inputs-and-outputs)
- [How it works, step by step](#how-it-works-step-by-step)
- [Editing the source document safely](#editing-the-source-document-safely)
- [Changing how the document is split](#changing-how-the-document-is-split)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)

## Purpose

The Framework is written and reviewed as one long Markdown file, `docs/SAF Framework.md`. That is convenient for authors, but a single page with several thousand lines is hard to read on a website. The script cuts the file into one Quarto page per chapter and per value stream. While doing that, it fixes the links and image paths that the cut would otherwise break.

Rules that follow from this:

- **`docs/SAF Framework.md` is the single source of truth.** Edit only that file.
- **Never edit the generated `site/framework/*.qmd` pages.** They are overwritten on every render, and each one starts with a reminder:
  `<!-- GENERATED from docs/SAF Framework.md by scripts/split-framework.py - do not edit -->`
- **`site/framework/index.qmd` is the exception.** It is written by hand (the chapter overview), and the script never touches it. Its "About this document" box pulls in one generated file, `_document-info.md`, with `{{< include _document-info.md >}}`. That file holds the version, workgroup, creation date and version table, taken from the top of the source document.

## How it runs

### Automatically, through Quarto

`site/_quarto.yml` declares the script as a project pre-render step:

```yaml
project:
  pre-render: python3 scripts/split-framework.py
```

So Quarto runs it before every `quarto render` or `quarto preview` of the `site/` project. That covers your machine and both GitHub workflows (`.github/workflows/deploy-pages.yml` for production and `.github/workflows/pr-preview.yml` for pull-request previews). If the script exits with an error, the render stops, and so does the deployment.

### Manually

```sh
python3 site/scripts/split-framework.py
```

You can run this from any directory, because every path is resolved from the script's own location (`SITE = Path(__file__).resolve().parent.parent`). It needs Python 3 and nothing else; it uses only the standard library (`re`, `sys`, `unicodedata`, `pathlib`).

Running it by hand is the quickest way to check your edits to the source document before a full Quarto render.

### Generated files are not committed

The 18 generated pages and the `site/images/` folder (copied from `docs/images/`) are listed in the repository's root `.gitignore`. They exist only in working copies and CI runners, and never appear in commits or diffs.

`_document-info.md` is the exception: it is committed as an **empty placeholder**. Quarto expands `{{< include >}}` while it first scans the project, *before* the pre-render script runs. Without the placeholder, a fresh checkout (as in CI) fails with `Include directive failed ... could not find file .../_document-info.md`. The script then overwrites the placeholder, and the render uses the real content. After a local render, git shows the file as modified. Don't commit that change; discard it with `git restore site/framework/_document-info.md`, or hide it once with `git update-index --skip-worktree site/framework/_document-info.md`.

## Inputs and outputs

| Constant | Value | Meaning |
|---|---|---|
| `SITE` | `site/` | The Quarto project folder |
| `SOURCE` | `docs/SAF Framework.md` | The single source document |
| `OUT_DIR` | `site/framework/` | Where the pages are written |
| `IMAGES_SRC` | `docs/images/` | The images used by the source document |
| `IMAGES_OUT` | `site/images/` | Where those images are copied for the site |

The `PAGES` list defines what gets generated. Each entry is `(file name, page title, regex for the heading that starts the page)`:

| Output file | Page title | Starts at the line matching |
|---|---|---|
| `introduction.qmd` | Introduction and Scope | `^# Preface\s*$` |
| `motivation.qmd` | Motivation | `^# Motivation\s*$` |
| `strategy.qmd` | Strategy | `^# Strategy\s*$` |
| `business-architecture.qmd` | Business Architecture | `^# Business Architecture\s*$` |
| `steady-states.qmd` | Steady-State Architecture | `^# Steady-State Architecture\s*$` |
| `value-chain.qmd` | Statistical Data Value Chain | `^# Statistical Data Value Chain\s*$` |
| `vs-01.qmd` | VS-01 Data Acquisition and Ingestion | `^### VS-01 ` |
| `vs-02.qmd` | VS-02 Data Standardization and Integration | `^### VS-02 ` |
| `vs-03.qmd` | VS-03 Data Editing and Enrichment | `^### VS-03 ` |
| `vs-04.qmd` | VS-04 Estimation, Analysis, and Statistical Modeling | `^### VS-04 ` |
| `vs-05.qmd` | VS-05 Statistical Product Composition | `^### VS-05 ` |
| `vs-06.qmd` | VS-06 Dissemination and Service Delivery | `^### VS-06 ` |
| `vs-07.qmd` | VS-07 Governance and Compliance | `^### VS-07 ` |
| `vs-08.qmd` | VS-08 Innovation and Methodological Development | `^### VS-08 ` |
| `vs-09.qmd` | VS-09 Infrastructure and Platform Enablement | `^### VS-09 ` |
| `vs-10.qmd` | VS-10 Customer and Stakeholder Engagement | `^### VS-10 ` |
| `data-application-architecture.qmd` | Data and Application Architecture | `^# Data and Application Architecture\s*$` |
| `technology-architecture.qmd` | Technology Architecture | `^# Technology Architecture\s*$` |

The "Introduction and Scope" page starts at `# Preface`, so it holds the Preface, Acknowledgements and Introduction chapters together.

The script also writes **`site/framework/_document-info.md`** (constant `DOC_INFO`), which `index.qmd` includes. Quarto does not turn files whose names start with `_` into pages of their own.

## How it works, step by step

The whole job happens in `main()`, which relies on a few small helpers.

### 0. Copy the images (`copy_images`)

Everything in `docs/images/`, subfolders included, is copied to `site/images/`. Existing files are overwritten, so an edited image always reaches the site. Nothing is ever deleted (see [Known limitations](#known-limitations)). This makes `docs/images/` the single source for images, just as `docs/SAF Framework.md` is for text. An image referenced as `images/<file>` therefore displays both when the Markdown is viewed on GitHub and on the website.

### 1. Read the source

`SOURCE` is read as UTF-8 and split into a list of lines. All later steps work with line indexes.

### 2. Find where each page starts (`find_starts`)

For each entry in `PAGES`, in order, the script looks for the first line matching that entry's regex. The search starts just **after** the previous page's start line (`cursor`), which has two effects:

- Pages always come out in the order of `PAGES`, and that order must match the order in the document.
- A pattern can only match below the previous page's heading, so an identical heading earlier in the file (in the manual table of contents, for example) is never picked by mistake.

If a pattern matches nothing, the script stops at once with `no heading matching ... for page '...'` (see [Troubleshooting](#troubleshooting)).

**Where the value stream pages start.** The value streams are level-3 headings inside the chapter `# Statistical Data Value Chain`: `### VS-02 Data Standardization and Integration`, grouped under `## Primary value streams` and `## Supporting value streams`. The pattern `^### VS-02 ` (with the trailing space) matches only that chapter heading. The stage headings inside a stream, such as `##### VS-02.1 Profile and Assess Data Structure`, are deeper and have a `.` after the number, so they do not match.

### 3. Cut the document into page bodies

Each page runs from its start line up to the line before the next page's start, and the last page (`technology-architecture`) runs to the end of the file:

```python
ends = starts[1:] + [len(lines)]
bodies = {name: normalise(title, lines[s:e]) ...}
```

`normalise` then turns each slice into a stand-alone page, in three steps:

1. **Drop the opening heading if it repeats the page title** (see step 6), keeping its anchor.
2. **Drop a heading left at the very end of the page with nothing below it.** `## Supporting value streams` sits between VS-06 and VS-07 in the source, so it would otherwise close the VS-06 page.
3. **Raise the headings so that the shallowest one is level 2.** The sections of a value stream are level 4 in the source (`#### 1. Purpose and value created`); on the stream's own page they become level 2, so they appear in the page's table of contents. Pages that already start at level 2 are unchanged.

Everything **above** `# Preface` goes on no chapter page. Part of it feeds the document information (step 3b), and the rest (the title and the hand-written "Content" list of links) is dropped, because Quarto's sidebar and table of contents replace it.

### 3b. Build the document information (`document_info`)

From the lines above `# Preface`, the script reads:

| In the source | Becomes |
|---|---|
| `Current version: 0.5` | `**Version 0.5.**` |
| `Workgroup SAF: <names>` | `Prepared by the SAF workgroup: <names>.` |
| `Created on: 07-07-2025` | `Created 07-07-2025.` |
| the first block of consecutive lines starting with `\|` | the version table, copied unchanged |

Each label is matched at the start of a line, and the rest of the line is taken as the value (without a trailing full stop). The result, with the usual GENERATED comment on top, is written to `site/framework/_document-info.md`. If a label or the table is missing, the script stops with an error, so the box on the website can never quietly go stale.

### 4. Collect the anchors on each page (`headings`, `page_anchors`, `slugify`)

Fixing links later requires knowing which page each heading anchor ended up on. For every page, `page_anchors` builds the set of anchors of its headings:

- `headings(lines)` yields every Markdown heading (`#` to `######`) that is **not** inside a fenced code block. A line starting with ```` ``` ```` or `~~~` switches the "inside fence" state on or off. Without this, comment lines that begin with `#` inside code blocks or mermaid diagrams would count as headings.
- If a heading has an explicit identifier, as in `## Drivers {#drivers}`, that identifier is used.
- Otherwise the anchor is computed by `slugify`, which imitates the automatic identifiers Pandoc and Quarto give headings:
  1. Replace links `[text](url)` with their text.
  2. Remove the emphasis and code markers `` ` ``, `*` and `_`.
  3. Normalise the Unicode (NFKC) and convert to lowercase.
  4. Remove every character that is not a letter, a digit, whitespace, `.`, `-` or `_`.
  5. Replace runs of whitespace with `-`.
  6. Strip leading digits and the characters `.`, `-` and `_`. If nothing is left, use `section`.

  For example, `## Value Streams **[T1]**` becomes `value-streams-t1`.

The result is `anchors`, a dictionary `{page name: set of anchors on that page}`.

### 5. Rewrite each page

Every line of every page is processed. Lines inside fenced code blocks are copied unchanged. All other lines get two rewrites.

**a. Image paths.** Generated pages sit in `site/framework/`, one level below the site root, so image paths get one `../` more. All three forms are handled: `](images/` becomes `](../images/`, `](<images/` becomes `](<../images/` (the angle-bracket form Markdown needs for file names with spaces), and `src="images/` becomes `src="../images/` (raw HTML `<img>`). Images therefore resolve to `site/images/`, where step 0 copied them.

**b. Internal links.** The source document uses links within the same file, such as `[Drivers](#drivers)`. After the split, the target heading may be on a different page. The regex `ANCHOR_LINK` finds each `[text](#target)`, and `relink` decides what to do with it:

1. **The target is on the current page:** leave the link unchanged.
2. **Exactly one other page has the target:** rewrite it to `[text](other-page.qmd#target)`. Quarto turns `.qmd` links into `.html` links when it renders.
3. **No page has the target.** This usually means a heading was renamed or lost its `{#id}`. The script then computes `slugify(text)` from the **link text** and checks whether exactly one page has a heading with that anchor. If so, it uses that heading and prints a warning, because the source document should still be fixed.
4. **Still nothing, or several pages have the target:** the link stays as it is and the problem is recorded.

Links to external URLs, and links like `page.qmd#x` that already name a file, never match `ANCHOR_LINK`, so they are left alone.

### 6. Write the pages

Each page is written to `site/framework/<name>.qmd` as:

```
---
title: "<title from PAGES>"
---
<!-- GENERATED from docs/SAF Framework.md by scripts/split-framework.py - do not edit -->

<page body, trailing blank lines removed>
```

If the page's opening heading repeats its title (`# Business Architecture`, or `### VS-01 Data Acquisition and Ingestion`), the heading is dropped, because Quarto already shows the title above the page. Its anchor is kept as an empty `[]{#id}` span, so links to it still land at the top of the page. The introduction page keeps its `# Preface` heading, which differs from its title.

### 7. Report

- If any link could not be resolved, the script exits with a non-zero status and lists all of them. Quarto then stops the render. Note that the pages have **already been written** by then, so a local preview may still show them.
- Otherwise it prints `split-framework: wrote 18 pages and _document-info.md to site/framework, copied N images to site/images`.

Warnings and errors go to stderr, and each starts with `split-framework:`.

## Editing the source document safely

Most edits to `docs/SAF Framework.md` need no thought about the script. The following do:

- **Keep the document information above `# Preface`:** the lines starting with `Created on:`, `Workgroup SAF:` and `Current version:`, and the version table. Update them there. They appear on the Framework index page.
- **Keep the eight top-level headings exactly as they are, and in this order:** `# Preface`, `# Motivation`, `# Strategy`, `# Business Architecture`, `# Steady-State Architecture`, `# Statistical Data Value Chain`, `# Data and Application Architecture`, `# Technology Architecture`. Each one must be alone on its line (trailing spaces are fine).
- **Keep the value stream chapter headings in the form `### VS-NN Name`:** level 3, `VS-` followed by two digits, a space, then the name. Keep them in order, VS-01 to VS-10, inside `# Statistical Data Value Chain`. The VS-10 page ends where `# Data and Application Architecture` starts, so that chapter must stay below the value streams.
- **Keep the sections of a value stream at level 4 and deeper.** On its own page each stream is raised so that its shallowest heading becomes level 2; a stray level-2 or level-3 heading inside a stream would stop that.
- **A heading with nothing below it at the end of a page is dropped.** This is how `## Primary value streams` and `## Supporting value streams` disappear from the site (the sidebar shows those groups instead). Do not link to such a heading.
- **Internal links (`[text](#anchor)`) must point to a heading that exists, and each anchor must be unique across the whole document.** If two pages have a heading with the same anchor, a link to it is ambiguous and the build fails. When two headings have the same text, give one of them an explicit `{#unique-id}`.
- **Prefer explicit `{#id}`s on headings you link to.** The heading text can then change without breaking links.
- **Images:** put the file in **`docs/images/`** and reference it as `![Caption](images/<file>)`, or `![Caption](<images/<file with spaces>>)`, on a line of its own with blank lines around it. Quarto then renders it as a captioned figure, in the PDF as well. Avoid raw HTML `<img>` tags (the PDF drops them) and images hosted at GitHub `user-attachments` URLs (they live outside the repository).
- **Code fences:** close every ```` ``` ```` or `~~~` block you open. An unclosed fence makes the script treat the rest of the page as code, so its headings and links are skipped.
- **Mermaid diagrams:** never put a `;` in a label or message. Mermaid treats it as the end of a statement, so the whole diagram fails with a syntax error. Use `,` instead, or write it as `#59;`.

## Changing how the document is split

To add, remove or rename a generated page:

1. **Edit `PAGES`** in `split-framework.py`. Order matters: entries must be in the order their start headings appear in the document. Make the regex specific enough to match only the intended heading.
2. **Update the sidebar** in `site/_quarto.yml` (`website.sidebar ... contents`), so the page appears in navigation.
3. **Update the list of generated files** in the root `.gitignore`, so the new file is not committed by accident.
4. **Update the chapter table** in `site/framework/index.qmd`, which is written by hand.
5. Run `python3 site/scripts/split-framework.py` and then `quarto preview site` to check the result.

When you rename or remove a page, delete the old generated `.qmd` from your working copy. The script never removes files.

## Troubleshooting

### `split-framework: no heading matching '<regex>' for page '<name>' in SAF Framework.md`

The heading that starts page `<name>` was not found below the previous page's start. Typical causes:

- The heading was renamed, or its level changed (`#` versus `##`).
- A value stream chapter heading no longer has the form `### VS-NN Name` (a `.0` was added after the number, for example).
- Chapters were reordered, so the heading now comes *before* the previous page's start.

Fix the heading in the source document, or adjust the regex in `PAGES` if the change was intentional.

### `split-framework: no 'Current version:' line before '# Preface' in SAF Framework.md` (or `Workgroup SAF:`, `Created on:`, `no version table`)

The document information at the top of the source document was removed, renamed or moved below `# Preface`. Restore that line with its exact label, or restore the table.

### `split-framework: warning: <page>: #<target> not found, linked to #<slug> (heading '<text>') instead`

A link points to an anchor that no longer exists. The script guessed the right heading from the link text, so the site still works, but the guess may be wrong. Fix the link in the source, or put the explicit `{#<target>}` back on the heading. For example, this warning appeared after the `{#pragmatic-steady-states}` id was dropped from a heading. Adding the id back fixed it:

```
split-framework: warning: business-architecture: #pragmatic-steady-states not found,
linked to #applying-the-steady-states-pragmatically (heading 'Applying the steady states pragmatically') instead
```

### `split-framework: unresolved internal links:` followed by `<page>: link to #<target> has no target page` / `several target page`

- **"no target page"**: no heading anywhere has this anchor, and the link text did not lead to exactly one heading either. Fix the link target, or add `{#<target>}` to the intended heading.
- **"several target page"**: more than one page has a heading with this anchor. Give the intended heading a unique explicit `{#id}` and link to that.

### A link works but lands at the wrong place, or at the top of the page

`slugify` only approximates Pandoc's algorithm. For unusual headings (symbols, emoji, unusual punctuation) the two can disagree. The page is then right but the `#anchor` is not. Add an explicit `{#id}` to the heading and link to it.

## Known limitations

- **Fence detection is a simple toggle.** Any line that starts with ```` ``` ```` or `~~~` flips the state. Fences nested inside other fences, or fences of different lengths, are not handled.
- **Only inline anchor links `[text](#id)` are rewritten.** Reference-style links (`[text][ref]`), raw HTML anchors (`<a href="#id">`) and bare `#id` text are left unchanged, and will break if their target is on another page.
- **Images are copied, never deleted.** A file removed or renamed in `docs/images/` stays in your local `site/images/` until you delete it. CI always starts from a clean checkout, so the published site is not affected.
- **Page titles come from `PAGES`,** not from the document headings. When you rename a chapter in the source, update its title in the script too.
- **Generated pages are written even when the run fails,** and old pages are never deleted.
- **Only the first table before `# Preface` is used** as the version table. Any other table above `# Preface` is ignored.
- **`_document-info.md` is a tracked file that every render overwrites,** so it shows as modified after a local render (see [Generated files are not committed](#generated-files-are-not-committed)). Rendering `index.qmd` on its own, without the pre-render step, shows an empty box.
