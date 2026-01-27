# Getting Set Up

> ⚠
This setup is intended for developers working on the Mexer project. It relies on a PostgreSQL database configuration that is specific to the development team and is not publicly accessible. The necessary connection files (.pgpass and .pg_service.conf) contain credentials and service details for internal databases (MexerDB, SandboxDB, and Users) and must be provided separately.
If you're not part of the development team or do not have access to these files, you will not be able to run Mexer as described here.
However, you’re welcome to tailor the setup to work with your own databases or environment, just make sure to adjust the configuration files and Docker settings accordingly.


## Running Mexer

[Docker](https://www.docker.com/) is the only software prerequisite for running Mexer.

Mexer runs in one of two modes, **local** mode or **production** mode. In local mode, Mexer connects to a local database containing dummy data. In production mode, Mexer connects to the production database.

An environment file at the root of the repository (`.env`) is used to configure the setup of Mexer. This file is not tracked by version control and must be constructed manually.

Once the `.env` file is configured correctly, run the following command to start Mexer:

```bash
docker compose --profile <profile> up -d
```

This command stops Mexer:

```bash
docker compose --profile <profile> down -v
```

### Running Locally

Mexer can be run locally "out of the box". To do so, set up your environment variables as follows:

```env
email_password=
django_secret_key=
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_PASSWORD=admin
DJANGO_SUPERUSER_EMAIL=admin@test.test
```

The values supplied for `SUPERUSER_USERNAME` and `SUPERUSER_PASSWORD` may be anything. They are used to log in locally as admin. The values of `email_password` and `django_secret_key` are ignored; the variables must be present but may be empty.

The profile must be specified as `local` in the `docker compose` command.

### Production

There are also a few files that need to be in place for Mexer to connect to the external database:

* `.pgpass`
* `.pg_service.conf`

(Running Mexer locally does *not* require these files.)

The files should be placed inside of the `Mexer_site` directory and their structure is as follows. You will need to be provided with the missing values.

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

Each of these files should have three entries, which correspond to MexerDB, SandboxDB, and Users.

The environment variables must also be updated. The correct `email_password` and `django_secret_key` values must be provided or copied from the `mexer.site` server.

The profile must be specified as `production` in the `docker compose` command.