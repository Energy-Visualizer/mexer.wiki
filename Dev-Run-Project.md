# Getting Set Up

> ⚠
This setup is intended for developers working on the Mexer project. It relies on a PostgreSQL database configuration that is specific to the development team and is not publicly accessible. The necessary connection files (.pgpass and .pg_service.conf) contain credentials and service details for internal databases (MexerDB, SandboxDB, and Users) and must be provided separately.
If you're not part of the development team or do not have access to these files, you will not be able to run Mexer as described here.
However, you’re welcome to tailor the setup to work with your own databases or environment, just make sure to adjust the configuration files and Docker settings accordingly.


## Running Mexer

[Docker](https://www.docker.com/) is the only software prerequisite for running Mexer.

The Mexer project has infrastructure to run either locally or deployed, both of which require an environment file of the structure

```env
email_password=<random okay for testing>
django_secret_key=<random okay for testing>
local=true
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_PASSWORD=admin
DJANGO_SUPERUSER_EMAIL=admin@test.test
```

### Running Locally

A local run of Mexer utilizes two containers: one for the Mexer project and one for a mock database.

Mexer is ready to run locally "out of the box" by executing the `up` script in the project root:

```
sudo ./up
```

### Deploying

There are also a few files that need to be in place for Mexer to be "fully deployed" and connect to an external database:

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

Once Docker and the files are setup, Mexer can be deployed with the `deploy` script in the project root

```
sudo ./deploy
```

## Developing Mexer

Firstly, clone the GitHub repository. Cloning the `develop` branch is recommended, as it should have the most recent development changes before they are merged into `main`.

In the directory that results after cloning, there will be a child directory called `Mexer_site`. **Inside `Mexer_site` should be placed the `.pgpass` and `.pg_service.conf` files.**

The pg files should have these relative paths.
`<cloned directory>/Mexer_site/.pgpass`
`<cloned directory>/Mexer_site/.pg_service.conf`

If they are next to `manage.py`, they are in the correct spot.

With those files set up, the local clone of Mexer should be ready to run with the following commands.
