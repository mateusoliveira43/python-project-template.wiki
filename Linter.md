> Lint, or a linter, is a static code analysis tool used to flag programming errors, bugs, stylistic errors and suspicious constructs.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Lint_(software))

The template enforces linting in two ways:
- [Prospector](https://github.com/PyCQA/prospector): if there are unused imports, style breaks or not optimized code, for example, the command `dev lint` will call Prospector to indicate them.
- [hadolint](https://github.com/hadolint/hadolint): if there are , the command `./scripts/docky.py lint` will call hadolint to indicate them.