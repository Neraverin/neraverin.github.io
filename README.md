# neraverin.github.io

A personal blog about software development, project management, and product
management. The site is a Jekyll-based archive migrated from WordPress and is
published with GitHub Pages.

## Technology stack

- [GitHub Pages](https://pages.github.com/) for hosting and deployment
- [Jekyll](https://jekyllrb.com/) as the static site generator
- The [Cayman](https://github.com/pages-themes/cayman) GitHub Pages theme
- Liquid templates for layouts and URL generation
- Markdown and HTML for page and post content
- Sass for site-specific styling

## Build with Docker

Ruby does not need to be installed on the host. From the repository root, run:

```sh
docker run \
  --name neraverin-jekyll-build \
  --user "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -e BUNDLE_PATH=/site/vendor/bundle \
  -v "$PWD:/site" \
  -w /site \
  ruby:3.2-bookworm \
  bash -lc 'bundle install && bundle exec jekyll build'
```

The generated site is written to `_site/`.

Run the same build container again without creating or downloading anything:

```sh
docker start -ai neraverin-jekyll-build
```

## Run a local preview with Docker

```sh
docker run \
  --name neraverin-jekyll-preview \
  --user "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -e BUNDLE_PATH=/site/vendor/bundle \
  -p 4000:4000 \
  -v "$PWD:/site" \
  -w /site \
  ruby:3.2-bookworm \
  bash -lc 'bundle install && bundle exec jekyll serve --host 0.0.0.0 --port 4000'
```

Open <http://localhost:4000>. Jekyll watches source files and rebuilds the site
while the container is running. Stop the preview with `Ctrl+C`.

Restart the existing preview container with:

```sh
docker start -ai neraverin-jekyll-preview
```

## Context for coding agents

- `_config.yml` contains the GitHub Pages and Jekyll configuration.
- `index.md` uses `_layouts/home.html` and renders the post archive.
- `_layouts/default.html` extends the Cayman page shell with the shared header
  navigation and the home-page footer navigation.
- `_layouts/page.html` and `_layouts/post.html` render regular pages and posts.
- `_posts/` contains the blog posts. Keep the `YYYY-MM-DD-slug.md` naming
  convention and preserve existing front matter.
- `about-me.md` and `open-product-management.md` are standalone pages with
  explicit permalinks.
- `assets/css/style.scss` imports the configured theme before applying local
  styles.
- Use Jekyll's `relative_url` Liquid filter for internal links so the site also
  works when a `baseurl` is configured.
- Do not edit generated files in `_site/` or installed dependencies in
  `vendor/`. Change the source files and rebuild instead.
- Most published content is in Russian; preserve its language unless a task
  explicitly requests translation.
- Before handing off a change, run the Docker build and check `git diff --check`.
