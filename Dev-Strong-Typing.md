Strong typing is an important characteristic of all modern, safe software. All Python code should be properly annotated, and web scripts should be written in TypeScript.

To take maximum advantage of Python's type annotations, it's useful to get type hints for Mexer's dependencies (Django most prominently). These dependencies are not present in the repo, as they are installed by Docker when building the image, so editors may struggle to provide type hints, and stricter static analyzers will complain about unknown imports with warnings or errors.

To resolve these errors and enable full static type-checking, you should create a virtual environment.

# Python virtual environments

The Python docs have information on creating virtual environments at https://docs.python.org/3/library/venv.html.

Within the virtual environment, you can install the project requirements.

```
pip install -r requirements.txt
pip install django-stubs
```

Make sure your editor is directed to use the virtual environment's interpreter.

