Tests assure the code does what it is supposed to do.

The template enforces testing in two ways:
- [pytest](https://github.com/pytest-dev/pytest): to write and execute tests and enforce all tests executed were sucessful.
- [pytest-cov](https://github.com/pytest-dev/pytest-cov): a plugin for pytest to write coverage report and enforce 100% coverage.

The command `pytest` will run the project tests and measure and write the coverage report. To only run the tests, without measuring code coverage, run `pytest --no-cov`.

A good idea is to organize your different tests in folders, like `unit` and `integration`. Then, to run only the unit tests, run `pytest tests/unit`.