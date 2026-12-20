# `_data/brand/`: brand data for this site

The brand pages build from these files. They are this site's own: nothing copies them in from another repo, and no check compares them with one.

## What's here

| File | What it carries | Page that reads it |
|---|---|---|
| `colors.yml` | Color families and tints, primary and secondary palettes, color meanings, the list of allowed hex values | Colors, Visual style |
| `typography.yml` | Typefaces, weights, scale | Typography |
| `logo-rules.yml` | Logo versions, clear space, minimum sizes, what not to do | Logos |
| `icons.yml` | Icon usage | Icons |
| `imagery.yml` | Photography and portraits | Imagery |
| `illustration.yml` | Illustration principles, visual style, types | Principles, Visual style, Illustration types |
| `voice-tone.yml` | Voice qualities and tone | Voice and tone |
| `brand-narrative.yml` | Mission, personality, messages for each audience | Brand narrative |
| `customer-brand-rules.yml`, `emoji-vocabulary.yml`, `outreach.yml`, `templates.yml` | Customer brand rules, approved emoji, outreach types, document templates | None |

## Changing the brand on the live site

Until the rebuilt site replaces this one, make the change here, by hand:

1. Edit the file in this folder. Some pages also carry their own wording, so search `pages/company/brand/` and change it there too.
2. Build the site (`JEKYLL_ENV=production bundle exec jekyll build`) and look at the pages in the table.
3. Open a pull request. Merging it deploys the live site.

A change made anywhere else doesn't reach this site, and a change made here doesn't reach anything else. Make it in both places if both need it.

The `synced_at`, `source_mirror` and similar keys inside the files record where the data first came from. Nothing reads them.
