# pycal.org

Source for [pycal.org](https://pycal.org) — the Python Calendaring Ecosystem website. Built with [Jekyll](https://jekyllrb.com/).

## Prerequisites

- [Ruby](https://www.ruby-lang.org/en/documentation/installation/) 3.4+ with its development headers (`ruby-dev` on Debian and Ubuntu)
- [pre-commit](https://pre-commit.com/)

## Setup

```sh
make dev
```

This installs [Bundler](https://bundler.io/) if it's missing, the gems into `vendor/bundle/`, and the pre-commit hooks.

## Local development

```sh
make livehtml
```

Open <http://localhost:4000>. The page reloads when you save a change.

To list all targets:

```sh
make help
```

On Windows, outside Git Bash, `make help` and `make dev` don't work, so run the commands directly:

```sh
bundle install
pre-commit install
bundle exec jekyll serve --livereload
```

## Deployment

Pushes to `main` are automatically built and deployed to GitHub Pages.

Read the Docs builds a preview of every pull request. A comment which contains a link to it will be added to the pull request. See `.readthedocs.yaml` for configuration.
