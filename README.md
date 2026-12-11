<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".assets/graph-society-content-dark.svg">
    <img src=".assets/graph-society-content.svg" width="960" alt="graphsociety/content: the Graph Society archive. Every note on graphsociety.org, kept as plain markdown, linked by hand.">
  </picture>
</p>


# Articles by [graphsociety.org](https://graphsociety.org/)

 
We use plain markdown to write the articles found at [graphsociety.org](https://graphsociety.org/). This repo contains only the raw `.md` files and some other assets. The site that renders this can be found at [graphsociety/graphsociety.org](https://github.com/graphsociety/graphsociety.org).
 
---
## Writing a note
 
Open this folder as a vault in [Obsidian](https://obsidian.md) or use any text editor that your comfortable with. Each article here is a `.md` file and the directory structure becomes the Quartz 5 sidebar `Explorer`.
 
### Frontmatter
 
```yaml
---
title: "Novelty, nanotech, and nonsense: the three stages of speculative engineering."
description: "One or two sentences. Shown in link previews and search results."
date: 2026-09-04
tags:
  - nanotech
  - self-organization
draft: false      # true keeps the note out of the built site
---
```
 
| Field | Purpose |
|---|---|
| `title` | Page title. Falls back to the file name. |
| `description` | Summary for previews, search and social cards. |
| `date` | Publication date, used for sorting and the RSS feed. |
| `tags` | Groups notes. Each tag gets its own listing page. |
| `aliases` | Other names the note can be linked by. |
| `permalink` | A fixed URL that overrides the file path. |
| `view` | Asks graphcraft for a specific layout, such as `home`. |
| `draft` | `true` keeps the note in the repo but off the site. |
 
### Linking
 
| You write | You get |
|---|---|
| `[[Is it alive?]]` | A link to that note, plus a backlink on it |
| `[[Is it alive?\|a question]]` | The same link, with custom text |
| `[[Is it alive?#Heading]]` | A link to a heading inside the note |
| `![[Is it alive?]]` | The other note embedded inline |
| `![[diagram.svg]]` | An image or other file embedded inline |
| `#tag` | A tag, same as listing it in frontmatter |
 
Every `[[link]]` becomes an edge in the graph view and a backlink on the page it points to. A link to a note that does not exist yet is fine.
 
### Files and images
 
Put images, PDFs and diagrams next to the notes that use them, preferably in a shared `.assets/` folder. Anything that is not markdown is copied to the site as it is.

---
 
## Previewing locally
 
You need the website repo, which pulls in this repo as a submodule:
 
```bash
git clone --recurse-submodules git@github.com:graphsociety/graphsociety.org.git
cd graphsociety.org/
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm i
 
# graphcraft and the dev server together:
npm start
 
# or only the static site:
npx quartz build --serve
```
 
The site runs at [`http://localhost:6565`](http://localhost:6565/) and rebuilds when a note changes.

---
 
## Publishing
 
1. Write or edit notes here and commit them.
2. In the website repo, update the `content` submodule to the new commit and push. The site will be rebuilt from that commit.
 
---
 
## Conventions
 
- **Titles may be claims or questions.** "Is it alive?" says more than "Life notes".
- **Cite sources** with their respective URL, and add useful ones to the `/chat#Links` chat room.
- **Working notes are welcome.** Half-finished is fine. Mark something `draft: true` only if it really should not be public yet.
- **Trust, but verify.** Say which claims you have checked yourself and which come from elsewhere.

#### Obsidian

These plugins are installed into the `.obsidian` directory:

1. obsidian://show-plugin?id=datacore
2. obsidian://show-plugin?id=discourse-graphs

---
 
<p align="center"><sub>STRANGE SYSTEMS DEPARTMENT • <i>Do NOT let the network escape.</i></sub></p>

