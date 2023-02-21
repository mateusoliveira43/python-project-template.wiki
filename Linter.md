> Lint, or a linter, is a static code analysis tool used to flag programming errors, bugs, stylistic errors and suspicious constructs.
>
> [Wikipedia](https://en.wikipedia.org/wiki/Lint_(software))

The template enforces linting in three ways: 
- [Prospector](https://github.com/PyCQA/prospector): if there are unused imports, style breaks or not optimized code, for example, Prospector will indicate them.
- [hadolint](https://github.com/hadolint/hadolint): if there are not optimized instructions in the Dockerfile, hadolint will indicate them. To run it, run `./scripts/docky.py lint`.
- [shellcheck](https://github.com/koalaman/shellcheck): if there warnings or suggestions instructions in shell files, shellcheck will indicate them. To run it, run `dev lint --shell`.

## Configuration

https://github.com/mateusoliveira43/python-project-template/blob/main/.prospector.yaml#L1-L14

https://github.com/mateusoliveira43/python-project-template/blob/main/tests/.prospector.yaml#L1-L4

## Running

The command `dev lint` (an alias to `prospector && prospector --profile tests/.prospector.yaml tests`) will check the project's Python code.

![prospector successful run](images/prospector_success.gif)

![prospector failure run](images/prospector_failure.gif)