# travisandalex-com

Hugo source for [travisandalex.com](https://travisandalex.com) — a travel/food
blog, currently on WordPress + HostGator. Migrated content is complete; the
site isn't deployed anywhere yet.

## Status

Holds the full real content archive (10 posts + About Us page, migrated from
a WordPress export) on a hand-rolled Hugo theme that closely follows the
original site's design (the WordPress "lovecraft" theme): Playfair Display +
Lato typography, the same `#fafafa`/`#ca2017` color scheme, a plain white
banner header, and a sidebar (About Us / Archives / Categories) matching the
original's widget styling. The homepage is a teaser-list (modernized away
from the original theme's "full post body on the homepage" pattern, which
doesn't scale), but each teaser and single post carries the same featured
photo the original did. Bolded pseudo-headings from the original WordPress
posts were converted to real Markdown headings during migration.

The 9 posts with photos are Hugo page bundles (`content/posts/<slug>/index.md`
+ `images/`). Photos were pulled from the still-live WordPress site and
placed back into each post by aligning the migrated Markdown paragraphs
against the original post HTML — most images had no bracketed placeholder at
all, so this recovers photos beyond just the few `*(photo: "...")*` markers
left over from the original migration.

Known gaps:
- Two captions in "Ireland, 2017" ("Blarney Castle" and "Kilkenny Castle –
  Long Hall") reference photos no longer present on the live site, so those
  caption pairs only got one photo each.
- The "Ireland, 2017" post references a planned follow-up post about Irish
  National Parks that was apparently never published on the original site —
  that gap is preserved as-is, not filled in.

### Roadmap

- [x] Hugo site scaffolded with a custom theme matching the original design
- [x] CI build-check workflow
- [x] Migrate the real WordPress archive (10 posts + About Us page)
- [x] Restore original photos into page bundles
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
