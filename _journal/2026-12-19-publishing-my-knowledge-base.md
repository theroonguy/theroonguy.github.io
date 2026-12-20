---
layout: journal
title: "Publishing my Personal Knowledge Base"
tags: [obsidian]
date: 2026-12-20 01:47
---

<img src="/img/journal/obsidian-quartz.png" style="height: auto; width: 100%; object-fit: cover;">

So, I just discovered an absolute game changer.

It turns out you can host your Obsidian vault online, beautifully, for _free_. And better yet, it can automatically run from the GitHub repository I already use for backing up my vault data, _and_ it has integrations with Bases, backlinks and properties, which are central to my workflow. Thanks to a software called <a href="https://quartz.jzhao.xyz/" class="inline">Quartz</a>, I can selectively publish my detailed notes on my research, processes, projects, experiences, and more, all the while seamlessly fitting into the way I currently use Obsidian.

<a href="/astral-stew" class="inline">Check it out here!</a>

## How it Works

So, I already have been using the third-party <a href="https://community.obsidian.md/plugins/obsidian-git" class="inline">git plugin</a> for Obsidian. Once connected to a private repository, I configured it to automatically commit and sync a couple minutes after edits. This is a great way to ensure that everything is backed up constantly.

Then, I built up what's called a GitHub Action with a single file, which automatically sends all of the vault files into quartz to deploy it through GitHub Pages. In a new file `/.github/workflows/deploy.yml`, and after a bit of tweaking, this is the script I used to generate the page:

<details>
<summary>Click to see the code</summary>
<pre><code>
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - main # Change to 'master' if that is your default branch
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # Needed for created/modified dates

      - name: "Copy only publish: true notes into a build folder"
        run: |
          mkdir -p _quartz_content
          # Copy only .md files that contain "publish: true" (preserving folder structure)
          grep -rlZ --include="*.md" \
            --exclude-dir=".git" --exclude-dir=".github" --exclude-dir=".obsidian" --exclude-dir=".trash" \
            -E "^publish:[[:space:]]*true[[:space:]]*$" . | \
            xargs -0 -r cp --parents -t _quartz_content/

          # Copy non-markdown assets (images, PDFs, canvas, base, etc.) so Quartz can include referenced ones
          find . -type f \
            -not -path "./.git/*" \
            -not -path "./.github/*" \
            -not -path "./.obsidian/*" \
            -not -path "./.trash/*" \
            -not -path "./_quartz_content/*" \
            -not -name "*.md" \
            -print0 | xargs -0 -r cp --parents -t _quartz_content/

      - name: "Convert %%...%% comments into true redacted black bars"
        run: |
          python3 -c '
          import glob, re

          def redact_match(m):
              # Replace every character with a non-breaking space so width matches without leaking text
              spaces = "\u00A0" * len(m.group(1))
              return f"<span class=\"redact\" aria-label=\"redacted\">{spaces}</span>"

          for path in glob.glob("_quartz_content/**/*.md", recursive=True):
              with open(path, "r", encoding="utf-8") as f:
                  content = f.read()
              # Replaces inline %%text%% (skips multi-line block comments)
              updated = re.sub(r"%%([^\n%]+?)%%", redact_match, content)
              if updated != content:
                  with open(path, "w", encoding="utf-8") as f:
                      f.write(updated)
          '

      - uses: quartz-community/action@v1
        with:
          directory: _quartz_content
          configuration: |
            extends: default
            configuration:
              pageTitle: astral stew
              baseUrl: theroonguy.github.io/astral-stew
              publishAssets: referenced
              theme:
                typography:
                  header: Space Mono
                  body: Space Mono
                  code: Space Mono
            plugins:
              - source: "@quartz-community/explicit-publish"
                enabled: true
              - source: "@quartz-themes/core"
                enabled: true
                options:
                  theme: Iridium
                  mode: both

              # --- Strip out duplicate heading & extra UI clutter ---
              - source: "@quartz-community/article-title"
                enabled: false
              - source: "@quartz-community/search"
                enabled: false
              - source: "@quartz-community/reader-mode"
                enabled: false
              - source: "@quartz-community/explorer"
                enabled: false
              - source: "@quartz-community/breadcrumbs"
                enabled: false
              - source: "@quartz-community/tag-list"
                enabled: false
              - source: "@quartz-community/recent-notes"
                enabled: false

              # --- Left Column (Top-left site title, inline darkmode toggle, & Graph View) ---
              - source: "@quartz-community/page-title"
                enabled: true
                layout:
                  position: left
                  priority: 10
              - source: "@quartz-community/darkmode"
                enabled: true
                layout:
                  position: left
                  priority: 20
              - source: "@quartz-community/graph"
                enabled: true
                options:
                  localGraph:
                    showTags: false
                  globalGraph:
                    showTags: false
                layout:
                  position: left
                  priority: 30

              # --- Right Column (Properties, Date/Read Time, TOC, Backlinks) ---
              - source: "@quartz-community/note-properties"
                enabled: true
                options:
                  includeAll: true
                  collapsed: false
                  excludedProperties:
                    - publish
                    - cssclasses
                    - aliases
                    - password
                    - shortlink
                    - title
                    - modified
                    - tag
                    - tags
                    - banner
                    - banner_y
                layout:
                  position: right
                  priority: 10
              - source: "@quartz-community/content-meta"
                enabled: true
                layout:
                  position: right
                  priority: 20
              - source: "@quartz-community/table-of-contents"
                enabled: true
                layout:
                  position: right
                  priority: 30
              - source: "@quartz-community/backlinks"
                enabled: true
                layout:
                  position: right
                  priority: 40

              # --- Content types & utilities ---
              - source: "@quartz-community/bases-page"
                enabled: true
              - source: "@quartz-community/canvas-page"
                enabled: true
              - source: "@quartz-community/obsidian-plugin-excalidraw"
                enabled: true
                options:
                  enableInteraction: true
                  darkMode: auto
              - source: "@quartz-community/short-permalinks"
                enabled: true
                options:
                  optIn: true
              - source: "@quartz-community/encrypted-pages"
                enabled: true
                options:
                  unlistWhenEncrypted: true

              # --- Footer ---
              - source: "@quartz-community/footer"
                enabled: true
                options:
                  links:
                    Website: https://theroonguy.github.io
                    GitHub: https://www.github.com/theroonguy
                    Discord Community: null

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
</code></pre>
</details>

Now, all I need to do is add the `publish: true` property to every note I want to share, and they're all visible on the web! Then, to tweak some of the styling, I created a new file in `/quartz/styles/custom.scss` and used the following code to better match what I wanted.

<details>
<summary>Click to see the code</summary>
<pre><code>

// Hide the Properties header bar & count
.note-properties-header,
.properties-header,
.note-properties > summary,
.note-properties > button {
  display: none !important;
}

// Optional: hide the "Created with Quartz..." line in the footer
footer > p {
  display: none;
}

:root,
body {
  --headerFont: "Space Mono", monospace !important;
  --bodyFont: "Space Mono", monospace !important;
  --codeFont: "Space Mono", monospace !important;
  --font-text: "Space Mono", monospace !important;
  --font-interface: "Space Mono", monospace !important;
  --font-monospace: "Space Mono", monospace !important;
  letter-spacing: -0.02em; // Pulls Space Mono characters slightly closer together
  line-height: 1.55;
}

html {
  font-size: 14.5px; // Default is 16px; use 14px if you want it even more compact
}


// Keep code blocks aligned so monospace indentation stays crisp
code,
pre {
  letter-spacing: -0.01em;
}

.redact {
  display: inline-block;
  background-color: var(--darkgray);
  border-radius: 2px;
  line-height: 1.1;
  vertical-align: baseline;
  user-select: none;
}


@media all and (max-width: 800px) {
  .page > #quartz-body {
    display: flex !important;
    flex-direction: column !important;

    // 1. Dissolve sidebars so individual widgets can be ordered on mobile
    .left.sidebar,
    .right.sidebar {
      display: contents !important;
    }

    // --- ROW 1 (Top): "astral stew" on left + moon toggle inline beside it ---
    .left.sidebar > .page-title {
      order: 1 !important;
      margin: 0.5rem 0 1rem 0 !important;
      font-size: 1.15rem !important;
      line-height: 1.4 !important;
      white-space: nowrap;
      width: fit-content !important;
    }

    .left.sidebar > .darkmode {
      order: 1 !important;
      // Sits inline right next to "astral stew" without clipping
      margin: -2.55rem 0 1rem 9.25rem !important;
      width: fit-content !important;
      height: 1.6rem !important;
      display: flex !important;
      align-items: center !important;
    }

    // --- ROW 2: Properties moved right above the note body on mobile ---
    .right.sidebar > :first-child {
      order: 2 !important;
      width: 100% !important;
      margin: 0.25rem 0 1rem 0 !important;
    }

    // --- ROW 3: Main note body ---
    .center {
      order: 3 !important;
      width: 100% !important;
    }

    // --- ROW 4: Remaining right-sidebar items (Date/Read Time, TOC, Backlinks) ---
    .right.sidebar > :nth-child(n + 2) {
      order: 4 !important;
      width: 100% !important;
      margin-top: 1rem !important;
    }

    // --- ROW 5: Graph View at the bottom ---
    .left.sidebar > :nth-child(n + 3) {
      order: 5 !important;
      width: 100% !important;
      margin-top: 1.25rem !important;
    }

    // --- ROW 6 (Very Bottom): Footer pinned below everything ---
    footer {
      order: 6 !important;
      width: 100% !important;
      margin-top: 1.5rem !important;
      margin-bottom: 1rem !important;
      padding: 0.75rem 0 !important;
      min-height: 0 !important;
    }
  }

  // Also ensure footer stays at the bottom if Quartz renders it outside #quartz-body
  .page > footer {
    order: 6 !important;
    width: 100% !important;
    margin-top: 1.5rem !important;
    margin-bottom: 1rem !important;
    padding: 0.75rem 0 !important;
    min-height: 0 !important;
  }
}

// Add breathing room inside metadata property link pills/cells
.note-properties a.internal,
.properties a.internal,
[class*="note-properties"] a.internal {
  display: inline-block;
  padding: 0.15rem 0.5rem !important; // Adds padding on both left and right
  margin: 0.1rem 0.25rem 0.1rem 0 !important; // Keeps multiple links spaced apart
  border-radius: 4px;
}
</code></pre></details>

Now, the moment I finish editing a file locally on my laptop in Obsidian, it automatically syncs to GitHub and deploys within minutes, making it an absolutely seamless process. This is legendary.

## What this means for my website

Some people use this Quartz + Obsidian as their entire personal website. And yeah, it's quite a bit easier to add content to it than to this one. So am I ditching my hand-made Jekyll website? 

Absolutely not! In fact, these two systems go really well together. Prior to this, I had tried to set up two different writing sections on my website. There are the **journals**, like this, which are timestamped and chronological, and then **nodes**, which are writings or collections which change over time. While I've been using journals plenty, the nodes have kind of been pushed to the side because of how weirdly they fit and how unclear it is on what to put in them.

This publishing of Obsidian can solve just that. Now, all of my actual nonlinear notes can be easily viewable in their own section of my site, they can be crosslinked with the journals (through hyperlinks), and I can maintain the more specially formatted writings here on the Jekyll site. I think it'll work out quite well.