---
title: Style Ideas
description: Collected Quartz styling inspiration and snippets to try later.
tags:
  - reference
  - quartz
---

A collection of Quartz styling ideas found on other digital gardens. These were the inspiration bank for the active **Nismo // Carbon** theme (see the bottom of this note) — the snippets below are kept as reference for future tweaks.

## Sources

- [jzhao.xyz](https://jzhao.xyz/) — decorative blockquotes and the landing page layout.
- [be-far.com](https://be-far.com/) — rounded floating sidebar card with a collapsible "On This Site" explorer. Source: [bfahrenfort/quartz](https://github.com/bfahrenfort/quartz/tree/v4).
- [quartz.eilleeenz.com](https://quartz.eilleeenz.com/) — styled info callouts and other custom Quartz tweaks; her [customization log](https://quartz.eilleeenz.com/Quartz-customization-log) documents the changes.

---

## 1. Decorative blockquotes (jzhao.xyz)

Plain Markdown blockquotes, styled with a large hanging quotation mark instead of the default left border.

**Markdown**

```markdown
> “Gardens … lie between farmland and wilderness … The garden is farmland that delights the senses, designed for delight rather than commodity.” — [Bernstein](http://www.eastgate.com/garden/Gardens.html)
```

or with a separate attribution line:

```markdown
> Your quote here.
>
> — Author, _Source_
```

**`quartz/styles/custom.scss`**

```scss
blockquote {
  border-left: none;
  margin: 1.5rem 0 1.5rem 2.5rem;
  padding-left: 0;
  position: relative;

  &::before {
    content: "“";
    font-family: var(--headerFont);
    color: var(--secondary);
    opacity: 0.4;
    font-size: 3.5rem;
    line-height: 1;
    position: absolute;
    top: 0;
    left: -2.5rem;
    transform: translateY(-0.08em);
  }
}

@media all and (max-width: 800px) {
  blockquote {
    margin-left: 1.75rem;

    &::before {
      font-size: 2.75rem;
      left: -1.75rem;
    }
  }
}
```

Note: `.transclude` shares the default blockquote styling in `base.scss`, so only `blockquote` is overridden here.

---

## 2. Landing page (jzhao.xyz)

Her home page is still `content/index.md` — the look comes from content, layout conditions, and custom CSS. The animated dappled light and sidebar departure board are custom scripts/components, not built-in Quartz.

### Content

Write the landing page in `content/index.md`, using links to the main sections/files. Use raw HTML with a custom class for decorative lines such as the greeting:

```markdown
<pre class="poetry">Welcome!</pre>

I’m building a personal engineering knowledge base here — a place to collect
notes, projects, and things I’m learning about.

Start here:

- [[01-Infrastructure/|Infrastructure]]
- [[02-Software-Engineering/|Software Engineering]]
- [[05-Projects/|Projects]]

<pre class="poetry">— your name :)</pre>
```

### Hide normal page chrome on the home page

In `quartz.config.yaml`, add `condition: not-index` to components that should not appear on `/`:

```yaml
- source: "@quartz-community/article-title"
  enabled: true
  layout:
    position: beforeBody
    priority: 10
    condition: not-index
```

Apply the same condition to `content-meta`, `note-properties`, `table-of-contents`, `graph`, `backlinks`, and optionally `explorer`. Breadcrumbs already use `not-index` in this vault.

### Home-only styling

The page slug is on `<body>`, so scope CSS to the home page with `body[data-slug="index"]`:

```scss
body[data-slug="index"] {
  article {
    font-size: 1.05rem;
  }

  .poetry {
    background: none;
    border: none;
    padding: 0;
    margin: 1.5rem 0;
    font-family: var(--headerFont);
    font-size: 1.6rem;
    color: var(--dark);
    white-space: pre-wrap;
  }

  article > ul {
    line-height: 1.8;
  }
}
```

### Sidebar extras

- “Selected Writing” / “Recent Notes” lists: enable `@quartz-community/recent-notes`, place it in `left` with `display: desktop-only`.
- The live departure board is a custom component/script. An approximation would be a custom HTML block plus CSS, or just the recent-notes plugin.

---

## 3. Floating sidebar + collapsible explorer tab (be-far.com)

The left sidebar is a rounded, sticky card with a chunky offset shadow that darkens on hover. The explorer is configured to start as a single collapsed "On This Site" heading with a rotating chevron, and the open/closed state is remembered. The explorer settings are built-in Quartz options:

```yaml
- source: "@quartz-community/explorer"
  enabled: true
  options:
    title: On This Site
    folderClickBehavior: collapse
    folderDefaultState: collapsed
    useSavedState: true
  layout:
    position: left
    priority: 50
```

The card look is CSS. On desktop only, the sidebar gets a border, radius, offset shadow, and fixed viewport-height sizing:

```scss
@use "./variables.scss" as *;

.page > #quartz-body .sidebar {
  margin: 0 32px 0 1rem;
  padding: 16px 16px 2px;
}

.page > #quartz-body .sidebar.left {
  @media all and not ($mobile) {
    border: 2px solid var(--gray);
    border-radius: 1rem;
    box-shadow: 8px 6px 0 0 var(--gray);
    top: 1rem;
    height: calc(100vh - 2rem);
    margin-bottom: 1rem;
    align-content: flex-start;
    transition:
      border 0.3s ease-in,
      box-shadow 0.3s ease-in;

    &:hover {
      border-color: var(--darkgray);
      box-shadow: 8px 6px 0 0 var(--darkgray);
    }
  }
}

[saved-theme="dark"] .page > #quartz-body .sidebar.left {
  @media all and not ($mobile) {
    border-color: var(--lightgray);
    box-shadow: 8px 6px 0 0 var(--lightgray);

    &:hover {
      border-color: #b2b4b6;
      box-shadow: 8px 6px 0 0 #b2b4b6;
    }
  }
}
```

The collapsed state itself is handled by the explorer's own JS: it toggles `.collapsed` on `.explorer`, rotates `.fold` 90°, hides `.explorer-content`, and stores folder state in `localStorage` (`useSavedState`). On mobile it already behaves as a slide-in drawer, so the card styling is scoped to desktop widths.

Note: v5's sidebar layout is grid-based like v4's, so these selectors should work, but check the spacing after future Quartz updates.

---

## 4. Cute info callout (quartz.eilleeenz.com)

The box on her home page is a standard Obsidian `[!info]` callout with custom styling (the cutout-style title is inspired by Kepano's Minimal theme). Markdown:

```markdown
> [!info] Optional title
> Body text of the info box.
> Can contain links, lists, images, etc.
```

The default Quartz callout is a tinted box with a border and icon. To get the “label cut into a double border” look:

```scss
.callout {
  border: 4px double var(--border);
  background-color: transparent;
  overflow: visible;

  > .callout-title {
    display: flex;
    align-items: flex-start;
    gap: 5px;
    width: fit-content;
    margin: -0.9rem 0 0 -0.75em;
    padding: 0 0.5em 0.25rem;
    background-color: var(--light);
    color: var(--darkgray);
    letter-spacing: 0.05em;
    font-variant-caps: all-small-caps;
    position: relative;
    z-index: 1;
  }

  > .callout-title > .callout-title-inner > p {
    color: var(--darkgray);
    margin: 0;
  }
}
```

Caveat from her notes: `overflow: visible` and the pulled-up title can interfere with the collapse animation on collapsible callouts. Works well for static callouts.

### Infobox card (also at quartz.eilleeenz.com)

Her customization log also includes a floated fact-card callout borrowed from the Morrowind Modding Wiki: a narrow bordered box with a hidden title, centred headers, and a full-width table. Useful for character/device/project fact sheets.

```markdown
> [!infobox]
>
> ## Device Name
>
> ![[image.png]]
>
> | Field  | Value           |
> | ------ | --------------- |
> | Type   | Microcontroller |
> | Status | Active          |
```

```scss
.callout[data-callout="infobox"] {
  --callout-icon: none;
  float: right;
  clear: right;
  width: 300px;
  margin: 0 0 10px 10px;
  padding: 5px;
  border: 1px solid var(--lightgray);
  background-color: transparent;
  display: grid;

  .callout-title {
    display: none;
  }

  h2,
  h3 {
    text-align: center;
    background-color: var(--lightgray);
    border-radius: 2px;
    max-width: 100%;
    margin: auto;
    padding: 4px;
    font-size: 17px;
  }

  h3 {
    font-size: 15px;
  }

  h2 a[role="anchor"],
  h3 a[role="anchor"] {
    display: none;
  }

  p {
    width: 100%;
    margin-block: 10px 0;
  }

  img {
    max-width: 100%;
    margin-left: auto;
    margin-right: auto;
    display: block;
  }

  table {
    width: 100%;
    margin: auto;
    font-size: 16px;
  }

  th,
  td {
    vertical-align: top;
    padding-left: 12px;
    padding-right: 0;
  }

  td {
    line-height: 1.6rem;
  }
}

@media screen and (max-width: 800px) {
  .callout[data-callout="infobox"] {
    float: none;
    width: 100%;
    margin: auto;
  }
}
```

---

## Other bits worth remembering

- **Sparkle divider** (eilleeenz): a centred, gray paragraph used as a section divider:

  ```markdown
  <p class="page-sparkle-divider">───✱*.｡:｡✱*.:｡✧*.｡✰*.:｡✧*.｡:｡*.｡✱ ───</p>
  ```

  ```scss
  .page-sparkle-divider {
    text-align: center;
    color: var(--gray);
    margin: 0;
  }
  ```

- **Page-scoped CSS**: `body[data-slug="index"]` / `[data-slug="some/page"]` targets a single page; selectors also support prefix/suffix matching like `[data-slug^="07-Learning/"]`.
- **Raw HTML in Markdown**: you can wrap elements in `<div class="my-class">...</div>` in a note and style `.my-class` in `custom.scss`.
- **Callout icon overrides**: custom callout types like `> [!tree]` or `> [!music]` can use any SVG via a CSS `mask-image` data URI.

---

## Adopted: Nismo // Carbon theme

The live theme is a dark-only, full-livery "Nissan GT-R R35 Nismo" look: carbon black canvas, Championship White type, Nismo Red used only as a signal accent. Implemented in `quartz/styles/custom.scss` with tokens configured in `quartz.config.yaml`.

- **Palette**: `--n0 #0a0b0d` page carbon, `--n1 #121418` panels, `--white #f4f4f1`, `--red #d81e2c` fills, `--red-text #ff3b45` links/text on dark.
- **Type**: Saira Condensed (uppercase display headings), Source Sans Pro body, IBM Plex Mono for codes, eyebrows and spec labels.
- **Chrome**: fixed 4px slanted splitter bar + redline scroll progress at the top, subtle diagonal carbon weave on the body.
- **Sidebar**: floating sticky carbon card with hard offset shadow that lifts and turns red on hover, livery decal in the top-right corner, collapsible "On This Site" explorer (starts collapsed, remembers state).
- **Content**: slanted red heading tags + ruler under H1/H2/H3, giant red hanging quote blockquotes, cut-out decal callout titles (warning family inverted in red), floating infobox data plate, slanted tri-colour `hr` (or `<div class="nismo-divider"></div>`).
- **Links and tables**: red links with hard bottom edge that invert to a red chip on hover; black header-bar tables with mono caps and red field labels; carbon code blocks with a red leading bar.
- **Home page**: `/` uses the hero + 4×2 livery-plate card grid + "PIT BOARD" info callout + `<pre class="poetry">` spec readout in `content/index.md`. Chrome (title, meta, properties, TOC, graph, backlinks) is hidden on `/` via `condition: not-index`.
- **Dark only**: the darkmode toggle is disabled and both colour schemes point at the carbon palette. `prefers-reduced-motion` disables the scroll redline and transitions.
