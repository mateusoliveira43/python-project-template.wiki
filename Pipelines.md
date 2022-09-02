The template has two pipelines:
- Continuous integration (CI): it is responsible for running the quality metrics in the code of a pull request, when it is created or updated, and also in the code of the main branch of the project, when it is updated or once a week by a schedule routine.
- Continuous Delivery (CD): it is responsible for updating the project documentation, when the code of the main branch is updated.

The idea of having them is both to assure the quality of the code delivered, but also to remember each (minimal) step a developer has to fullfil to make their code able to be merge into the main branch.

## pre-commit

Through [pre-commit](https://github.com/pre-commit/pre-commit), when creating a commit, some of the quality metrics are run locally, which can prevent unnecessary runs of the CI pipeline.

## Commits

Through [gitlint](https://github.com/jorisroovers/gitlint), all commit messages of the main branch(except the first one) and all commits to secondary branches are checked if they follow the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/).