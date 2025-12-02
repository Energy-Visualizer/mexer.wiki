# Getting Set Up

> ⚠
This setup is intended for developers working on the Mexer project. It relies on a PostgreSQL database configuration that is specific to the development team and is not publicly accessible. The necessary connection files (.pgpass and .pg_service.conf) contain credentials and service details for internal databases (MexerDB, SandboxDB, and Users) and must be provided separately.
If you're not part of the development team or do not have access to these files, you will not be able to run Mexer as described here.
However, you’re welcome to tailor the setup to work with your own databases or environment, just make sure to adjust the configuration files and Docker settings accordingly.


## Running Mexer

[Docker](https://www.docker.com/) is the only software prerequisite for running Mexer.

The Mexer project has infrastructure to run either locally or deployed, both of which require an environment file located a the top of the repository (named .env, ignored by git) of the structure

```env
email_password=<random okay for testing>
django_secret_key=<random okay for testing>
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_PASSWORD=admin
DJANGO_SUPERUSER_EMAIL=admin@test.test
```

### Running Locally

The local setup of Mexer utilizes two containers: one for the Mexer project and one for a mock database.

Mexer is ready to run locally "out of the box" by executing the docker compose script in the `mexer` directory:

```
sudo docker compose --profile local up -d
```

To view the Mexer site, navigate to `localhost:8000`.

To end the process:

```
docker compose down -v
```

### Deploying

There are also a few files that need to be in place for Mexer to be "fully deployed" and connect to an external database:

* `.pgpass`
* `.pg_service.conf`

(Running Mexer locally does *not* require these files.)

These files are both for connecting to Mexer's Postgres databases, and need to be set up before running. The files should be placed inside of the `Mexer_site` directory and their structure is as follows.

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

As of Summer 2024, each of these files should have three entries, which correspond to MexerDB, SandboxDB, and Users.

Once Docker and the files are setup, Mexer can be deployed by running the `production` profile:

```bash
sudo docker compose --profile production up -d
```
