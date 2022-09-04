Code format does not influence it's execution. Actually, a file with well formatted code is usually bigger then one with bad formatted code. But readability counts a lot, so this can never be an excuse. And more then readability, in my opinion, a well formatted code pass the message that the team cares for the code they write.

The template enforces code format in three ways:
- [black](https://github.com/psf/black) and [isort](https://github.com/PyCQA/isort): if there are lines too long or unsorted imports in Python files, for example, the command `dev format --check` will call black and isort to indicate them.
- [EditorConfig](https://github.com/editorconfig-checker/editorconfig-checker.python): if there are files without ending with a new line or files with wrong indentation, for example, the command `ec -verbose` will call EditorConfig to indicate them.
- [Prospector](https://github.com/PyCQA/prospector): if there are lines too long, for example, the command `dev lint` will call Prospector to indicate them.

To format the Python code with black and isort, run `dev format`. I like to let the commands separate, so a developer can see what would be formatted and learns the style.