# goeckner-robotics.github.io

Website for Goeckner Robotics Consulting LLC, served at <https://goeckner-robotics.github.io/>.

## Running locally

### With the dev container (recommended)

You need Docker and the VS Code Dev Containers extension.

1. Open the repo in VS Code and run **Dev Containers: Reopen in Container**. The first build runs `bundle install` for you.
2. Run the **Serve site** task (Ctrl+Shift+B), or in the container terminal:

   ```sh
   bundle exec jekyll serve --host 0.0.0.0 --livereload --force_polling
   ```

3. Open <http://localhost:4000>. Pages reload in the browser when you save a file.

### Without the dev container

Install Ruby and Bundler (see the [Jekyll docs](https://jekyllrb.com/docs/installation/)), then:

```sh
bundle install
bundle exec jekyll serve
```

The site is served at <http://localhost:4000>.

## Editing content

- Homepage: `index.md`. The "why us" strip comes from `_data/features.json`.
- Services: one Markdown file per service in `_services/`, ordered by `weight`.
- About and Contact: `about.md` and `contact.md`.
- Contact details: `_data/contact.yml`. Menus: `_data/menus.yml`.

## Deployment

Pushing to `master` builds and deploys the site to GitHub Pages through `.github/workflows/jekyll.yml`.

## Credits

Based on the [Jekyll Serif theme](https://github.com/zerostaticthemes/jekyll-serif-theme) by Zerostatic. Illustrations by [Icons8](https://icons8.com/illustrations/style--pixeltrue); feature icons by [Noun Project](https://thenounproject.com/).
