Security vulnerability scanners are important to assure the code can be run in a production environment.

The template enforces security in three ways:
- [Bandit](https://github.com/PyCQA/bandit): if there are security issues in the Python code, for example, the command `dev scan --code` will call Bandit to indicate them.
- [Safety](https://github.com/pyupio/safety): if there are security vulnerabilities in the Python dependencies, for example, the command `dev scan --dependencies` will call Safety to indicate them.
- [Snyk](https://snyk.io/): if there are security vulnerabilities in the Docker Image, for example, the command `./scripts/docky.py scan` will call Snyk to indicate them.

But this is not enough to assure the code is totally secure. Testing for protection against SQL injection and exception handling are others ways to increase the project security.