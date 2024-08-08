# Managements Scripts Overview

## List of scripts

## Live Check

The `live_check` is a simple bash? script is designed to check if the `DEBUG` setting in a Django project's `settings.py` file is set to `True`.
It uses the grep command to search for the string `DEBUG = True` in settings.pu. The `-q` option makes grep operate in quiet mode, where it only returns a status code and does not print the matched lines.

## up

The `up` script is a bash PowerShell? sctipt designed to build and run a Docker container for the Mexer application. It performs to main tasks: building the Docker image and running the Docker container with specific options.

- `docker build -t name_of_image .`
  Builds a Docker image using the Dockerfile located in the current direrctory
- `docker run -it --net=host -e email_password="DJANGO_SECRET_KEY"`
  Runs the Docker container with the specified options:

* `-it` allows interactive mode and allocates a pseudo-TTY
* `--net=host` sets the network mode to host.
* `-e email_password` sets an environment variable `email_password` with the value `DJANGO_SECRET_KEY` inside the container
