# Phette23's JavaScript Template

I write many small CLI tools & perform the same handful of setup steps for every project. This template automates those. See also: [Phette23's Python Template](https://github.com/phette23/python-tpl).

A [Copier](https://copier.readthedocs.io/) template for Node/JS projects. Includes:

- `pnpm` project with `eslint`
- `dependabot` monthly updates with a week-long cooldown period
- `mise` with .env file autoloaded
- `example.env` with `.env` gitignored

A design goal is to do a little work as possible, so there are very few setup prompts & my username & email are baked in. If you want to use this template, you'd do better to copy it, edit the files or extend the questions in [`copier.yml`](copier.yml), & use your own version.

## To Do or Not To Do

I haven't decided if these are worthwhile:

- Node version prompt. For now, it's 26 in [mise.toml](./template/mise.toml).

## Setup

```sh
uv tool install copier # Or use homebrew:
brew install copier
```

## Usage

```sh
copier copy --trust gh:phette23/js-tpl project_name
# answer the prompt question(s)
```

What you are `--trust`ing here are the [copier.yml](./copier.yml) `_tasks` scripts, which install the dependencies, initialize an empty git repo, and `mise trust` the project dir.

## License

[The Unlicense](https://unlicense.org/). Copyright-free and as is.
