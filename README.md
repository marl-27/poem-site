# poem-site

The website of the poet LA Martin, built with Jekyll and published by GitHub Pages at
lamartin.net.

## Where the content lives

| To change… | Edit this file |
|---|---|
| Published and forthcoming work | `_data/publications.yml` |
| Name, email (shown as plain text), Instagram handle, photo and its description | `_config.yml` (the `poet:` section at the top) |
| The menu | `_data/navigation.yml` |

You never need to touch the HTML to update content. GitHub Pages rebuilds the site
whenever a change is saved to the repository.

### Adding a new poem

Open `_data/publications.yml` and add an entry anywhere in the list. The site sorts
everything newest first:

```yaml
- title: New Poem
  journal: Journal Name
  year: 2026
  url: https://link-to-the-poem/
```

Optional extras: `month: 5` (orders pieces within a year), `forthcoming: true`
(shows a "Forthcoming" label), `prize: Commended` (shows any short label in the
same style, such as "Runner-up") and `closed: true` (the journal has closed: shows
"(now closed)" and never a link). Keep the two-space indentation; if it's wrong,
GitHub reports a failed build and the live site stays as it was.

## Local preview

```bash
bundle exec jekyll serve
```

Then open http://localhost:4000. Needs Ruby 3.3 from Homebrew on the PATH
(`/opt/homebrew/opt/ruby@3.3/bin`) and a UTF-8 locale.

## How the site is built

- `_layouts/default.html`: the page shell shared by every page (menu, header, footer).
- `_includes/publications.html`: lists the publications with the rules above.
- `index.html`, `contact.html`: each page's own layout.
- `style.css`, `fonts/`, `images/`: styling and assets.
