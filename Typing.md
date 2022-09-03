I do not like JavaScript, but I do like [TypeScript](https://www.typescriptlang.org/). And that made me want to have static typing in Python, which is not a static programming language, i.e. type checking analysis are performed without executing the code. For example, in Python you can define variables values without defining the variable type. In TypeScript you can not do this.

The template does not enforce this, but you could do it using [pydantic](https://github.com/pydantic/pydantic), for example, when parsing user inputs.

The template enforces typing with:
- [mypy](https://github.com/python/mypy): if there are objects without type hints or wrong typings, the command `mypy .` will indicate them.