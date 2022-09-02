This is the most important factor, in my opinion. What is it worth a code with all code quality metrics possible, but that I do not even know how to run it? If I do not know what is it purpose? If I do not know how to use it?

The template enforces documentation in two ways:
- [Prospector](https://github.com/PyCQA/prospector): if there are missing docstrings, or wrong docstrings formats, for example, the command `dev lint` will call Prospector to indicate them.
- [Sphinx](https://github.com/sphinx-doc/sphinx): if there are broken references in docstrings, for example, the command `dev doc --check` will call Sphinx to indicate them.

But this is not enough to assure a good documentation. To assure the documentation is good, it is needed people to read it and check if it answers the previous questions.

## A picture is worth a thousand :one::zero::zero::zero: words

When possible, use images, gifs and emojis :smiley: to facilitate the understanding of who is reading the documentation. Check this [FastAPI awesome example](https://fastapi.tiangolo.com/async/).

## How to contribute?

It is also extremely important to write the guidelines on how to contribute to a project (even if it not an open source one). People do want to help, but if they do not feel they can help, they probably will not.