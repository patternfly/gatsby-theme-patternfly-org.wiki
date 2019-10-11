## Goal
Have www.patternfly.org use this repo (gatsby-theme-patternfly-org) for shared site configuration, features, and parity between all of PatternFly's consumer documentation.

### Step 1: patternfly-next
- [x]  ~As of 2019/10/07, there's [a PR up to add gatsby-theme-patternfly-org to patternfly-next.](https://github.com/patternfly/patternfly-next/pull/2242)~ Merged.
  - [x] Completely changes docs from `index.js` files to `Component.md` markdown files.
- [x] Fix hot-reloading workspace
- Misc styles https://github.com/patternfly/patternfly-next/issues/2343

### Step 2: patternfly-react (ETA: 2 days)
- X Small refactors need to be made to patternfly-react since it already uses Markdown
  - X `## Example title` -> `js title=Example-title`
  - X Support JS example rendering
- X Setup React site nav
- (Slightly) refactor example CSS
- Small other bugs that will occur

## Step 2.5
- Fix core and React workspace bugs

### Step 3: patternfly-org (ETA: 7.25)
#### Feature parity
- .5 day: Setup to pull both -next and -react submodules
- .25 day: pretty core HTML
- .5 day: add design pages
- 1 day: Global search
- 1 day: context switcher + design markdown snippets
- 1 day: fullscreen thumbnail previews
- 3 days: Site styles and wonky example styles
#### Extra features
- .5 day: Release notes Table of Contents
- 2 days: write a proper aXe tool to work across all repos
- 4 days: version switcher, proper CI and release management, hiding sections of site