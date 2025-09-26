# README

## Setup
> [!Note]
> We're doing some new things here, namely, using the `pip` package manager to install optional extras for our python project to use.
> You don't need to understand pip to use it -- just know that it's taking care of finding other peoples' code online, and installing it to our system for us.
> There are other package managers besides pip, but pip usually comes with Python by default, so we're using it for convenience.
>
> We're also using virtual environments (venv)! We don't want to install all these useful Python packages all over our system, because that will pollute the space.  Imagine if we have 6 different python projects that we're working on, all with different requirements.  A venv will isolate those requirements from each other.

0. First time setup: Create a venv.  `python -m venv .venv` (Use the python module 'venv' to create a virtual environment in the directory called `.venv`).
1. (PyCharm users can ignore) Whenever you re-open this project, you will need to "source" the "virtual environment".
```bash
. .venv/Scripts/activate # Note that the first trailing . is important!
```
2. Install your dependencies.  `pip install -r requirements.txt`.
3. You're ready to go.  The entry point to this application is `src/main.py`.