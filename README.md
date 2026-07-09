# travisandalex-com

Hugo source for [travisandalex.com](https://travisandalex.com) — a travel/food
blog, currently on WordPress + HostGator. Migrated content is complete; the
site isn't deployed anywhere yet.

## Status

Holds the full real content archive (10 posts + About Us page, migrated from
a WordPress export) on a hand-rolled Hugo theme distinct from techdebtor.io's
— warm color palette, a banner-style header, and a teaser-list homepage
(modernized away from the original theme's "full post body on the homepage"
pattern, which doesn't scale). Bolded pseudo-headings from the original
WordPress posts were converted to real Markdown headings during migration.

Known gaps: no images were part of the export, so bracketed photo/gallery
placeholders (e.g. `*(photo: "Fried alligator")*`) remain as literal
italicized text. The "Ireland, 2017" post references a planned follow-up post
about Irish National Parks that was apparently never published on the
original site — that gap is preserved as-is, not filled in.

### Roadmap

- [x] Hugo site scaffolded with a minimal custom theme
- [x] CI build-check workflow
- [x] Migrate the real WordPress archive (10 posts + About Us page)
- [ ] Deployment pipeline (build + deploy to the homelab, replacing
      HostGator) — will live in `homelab-infrastructure`, in a future task

## Local development

```bash
hugo server -D
```

Visit http://localhost:1313. `-D` includes draft posts.

## Adding a post

```bash
hugo new posts/my-new-post.md
```

Fill in `title` and `categories` (`Recipe` or `Travel`) in the frontmatter,
then flip `draft: false` when ready to publish.

## Prerequisites

- [Hugo](https://gohugo.io/) extended, version pinned in
  `.github/workflows/build.yml` (`HUGO_VERSION`).

## CI

`.github/workflows/build.yml` runs on every push and on PRs to `main`: it
installs the pinned Hugo version, runs `hugo --minify --gc`, and uploads the
built `public/` directory as a workflow artifact. This is a build-check
only — it does not deploy anywhere yet.
