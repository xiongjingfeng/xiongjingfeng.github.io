# Jingfeng Xiong | Personal Homepage

Academic homepage of Jingfeng Xiong: <https://xiongjingfeng.github.io/>

Static single-page site, served by GitHub Pages straight from `main`. There is no
build step, no package manager, and no CI — a push to `main` is the deploy.

## Layout

```
index.html               all page content (bio, research, publications, product)
assets/styles.css        base styles
assets/layout-fixes.css  overrides + the <=700px responsive rules
assets/publications.json data source for the publication list
assets/og-card.png       1200x630 social preview image
assets/images/           section images
favicon.svg              site icon
robots.txt, sitemap.xml  crawler files
```

## Editing

- **Publications** live as literal markup inside `index.html`. `assets/publications.json`
  is the reference copy of the same data: change both, or the two drift apart.
- **Styles** are split in two. `layout-fixes.css` loads after `styles.css` and wins
  ties, so put overrides there rather than editing the minified base file.
- **Cache busting**: after editing a stylesheet, bump the `?v=` query on its
  `<link>` in `index.html`, otherwise returning visitors keep the old file.
- Anything committed to this repository is published publicly within a minute.

## Deploy

```sh
git add -A
git commit -m "Update homepage"
git push origin main
```

Pages rebuilds automatically; changes are usually live within a minute.
