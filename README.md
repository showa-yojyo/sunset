[![Deploy Jekyll site to Pages](https://github.com/showa-yojyo/sunset/actions/workflows/jekyll.yml/badge.svg)](https://github.com/showa-yojyo/sunset/actions/workflows/jekyll.yml)

# About this project

[マイ没日録](https://showa-yojyo.github.io/sunset/) is a personal diary built
with Jekyll that records the author's daily life, hobbies, and work.

Posts are stored by year and month under `_posts/` and are published to GitHub
Pages by GitHub Actions.

## Directories

- `_posts/` - entries for diary
- `_layouts/` - layouts of pages
- `_includes/` - common template parts
- `_sass/` - SASS sources for styling
- `assets/` - image, JavaScript, CSS files
- `_scripts/` - scripts for generating and updating entries
- `_config.yml` - Jekyll settings
- `.github/workflows/jekyll.yml` - settings of deploying to GitHub Pages

## Dependencies

- Ruby
- Bundler
- Jekyll 4.4

Dependencies are managed by `Gemfile` and `Gemfile.lock`.

## Previewing

Install the dependencies.

```sh
bundle install
```

Start the local server.

```sh
bundle exec jekyll serve
```

Open `http://localhost:4000/sunset/` in your browser.

To check a production-style build, run:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

The generated files are written to `_site/`.

## Adding a new entry

Place posts as Markdown files in `_posts/YYYY/MM/` using the following format.

```md
---
date: YYYY-MM-DD 23:59:59 +0900
title: N 日目（WEATHER）TITLE
---

Body
```

`_scripts/generate.py` creates a post template using today's date and elapsed
days.
`_scripts/new-post.sh` commits the post and applies it to the `master` branch.

## Deploying

When code is pushed to `master` or the workflow is run manually, GitHub Actions
builds the site and deploys it to GitHub Pages.
