# Getting Set Up

> ⚠
This setup is intended for developers working on the Mexer project. It relies on a PostgreSQL database configuration that is specific to the development team and is not publicly accessible. The necessary connection files (.pgpass and .pg_service.conf) contain credentials and service details for internal databases (MexerDB, SandboxDB, and Users) and must be provided separately.
If you're not part of the development team or do not have access to these files, you will not be able to run Mexer as described here.
However, you’re welcome to tailor the setup to work with your own databases or environment, just make sure to adjust the configuration files and Docker settings accordingly.


## Running Mexer

[Docker](https://www.docker.com/) and [PostgreSQL](https://www.postgresql.org/download/) are the only software prerequisites for running Mexer.

There are also a few files that need to be in place for Mexer as well:

* `.pgpass`
* `.pg_service.conf`

These are both for connecting to Mexer's Postgres databases, and need to be set up before running. The files should be placed inside of the `Mexer_site` directory and their structure is as follows.

```text
.pgpass structure:
<postgres host>:<postgres port>:<database name>:<username>:<password>

.pg_service.conf structure:
[Service Name]
host=<postgres host>
user=<username>
dbname=<database name>
port=<postgres port>
```

As of Summer 2024, each of these files should have three entries, which coorespond to MexerDB, SandboxDB, and Users.

Once Docker and the files are setup, Mexer can be run with the following two commands:

> ⚠ While this method works for *running* Mexer, it does not allow for developing Mexer. Please read below for [how to set up for development](#developing-mexer).

```bash
sudo docker build -t mexer \
    https://github.com/Energy-Visualizer/eviz.git#main

sudo docker run -itdp 8000:8000 --name mexer \
    -v <absolute path to .pgpass file>:/app/.pgpass:ro \
    -v <absolute path to .pg_service.conf file>:/app/.pg_service.conf:ro \
    -e email_password="<email password>" \
    -e django_secret_key="<Django secret key>" mexer
```

### Log File

If you also would like a persistant log file (that is, not just hidden away inside the container), a file name `general.log` needs to be present on your machine before running Mexer, similar to the `.pgpass` and `.pg_service.conf` files. If that file is available, simply add `-v <path to general.log>:/app/general.log:rw` to the docker run command.

Example:

```bash
sudo docker run -itdp 8000:8000 --name mexer \
    -v <absolute path to .pgpass file>:/app/.pgpass:ro \
    -v <absolute path to .pg_service.conf file>:/app/.pg_service.conf:ro \
    -e email_password="<email password>" \
    -e django_secret_key="<Django secret key>" \
    -v <path to general.log>:/app/general.log:rw mexer
```

## Developing Mexer

Firstly, clone the GitHub repository. Cloning the `develop` branch is recommended, as it should have the most recent development changes before they are merged into `main`.

In the directory that results after cloning, there will be a child directory called `Mexer_site`. **Inside `Mexer_site` should be placed the `.pgpass` and `.pg_service.conf` files.**

The pg files should have these relative paths.
`<cloned directory>/Mexer_site/.pgpass`
`<cloned directory>/Mexer_site/.pg_service.conf`

If they are next to `manage.py`, they are in the correct spot.

With those files set up, the local clone of Mexer should be ready to run with the following commands.

```bash
sudo docker build -t mexer .
sudo docker run -itp 8000:8000 --rm \
  -e email_password="<email password>" \
  -e django_secret_key="<Django secret key>" \
  mexer
```
