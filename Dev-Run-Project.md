Mexer can be run on two "profiles": **local** and **production**. The local profile
uses a local test database with dummy data. The production profile connects to the
production database; it is the profile used for deployment. Mexer developers
must be personally supplied with some files and environment variables to run the production
profile, but anyone may run the local profile.

The instructions below discuss how to run Mexer in either profile, as well as what
information must be provided to run the production profile.

To begin, clone the Mexer repository.

```bash
git clone https://github.com/Energy-Visualizer/mexer.git
```

Make sure **Docker** is installed on your machine.

## Environment variables

A few environment variables must be set for Mexer to run. The values of these variables depends
on which profile you want to run. Environment variables are loaded by Docker from a `.env`
file that must be created in the root directory of the repository and written manually.
**This file is not and should never be tracked by Git.**

### Local profile variables

No special values are needed to run Mexer on the local profile. You can paste
the following values into `.env`, and Mexer will work "out of the box":

```env
email_password=
django_secret_key=local
DJANGO_SUPERUSER_USERNAME=admin
DJANGO_SUPERUSER_PASSWORD=admin
DJANGO_SUPERUSER_EMAIL=admin@test.test
```

The values of `email_password` and `django_secret_key` are ignored, though the variables must still be present
and `django_secret_key` must be **non-empty**.
You may specify anything you choose for `DJANGO_SUPERUSER_USERNAME` and `DJANGO_SUPERUSER_PASSWORD`; the values
you specify here determine the superuser login credentials when running Mexer in the local profile.
The value of `DJANGO_SUPERUSER_EMAIL` is irrelevant.

### Production profile variables

The production profile of Mexer requires the `email_password` and `django_secret_key`
variables to be set to the proper values. Another Mexer developer must provide these values
to you. If you have server access, they can be found in the `/storage` directory.

The `DJANGO_SUPERUSER` variables are ignored by the production profile; you cannot login
as superuser using the specified values unless you are running the local profile.

## Database credentials

The production profile of Mexer connects to the production database. To do so,
the `.pgpass` and `.pg_service.conf` files must be created within the `Mexer_site`
directory. **These files are not and should never be tracked by Git.**

Another Mexer developer must provide these files to you. If you have server access,
they can be found in the corresponding location on the server.

Database credentials are not needed to run the local profile.

**Note:** After adding the database credential files, you will need to rebuild the image (see below).

## Connecting to the production database

Once you have all the above steps complete, you will need to be **on the Calvin network**
to connect to the database, using a VPN if necessary.

## Running Mexer

Make sure you have Docker installed on your machine and the Docker engine is running.
(You can launch Docker Desktop to start the Docker engine.)

Run the following command in the root of the repository to start Mexer:

```bash
docker compose --profile <profile> up -d
```

You must specify the appropriate value for `<profile>` (either `local` or `production`).

After all the containers are running, you can visit `localhost:8000` to see the app running.

You can stop Mexer with the following command:

```bash
docker compose --profile <profile> down -v
```

## Rebuilding

When you try to run Mexer for the first time, Docker will build the Mexer image.
Whenever you change `requirements.txt`, the image must be rebuilt so that the
relevant Python packages can be installed. To do so, run the following command.

```bash
docker compose --profile production build
```

(The profile doesn't matter; you **don't** need to build both profiles.)

If you want to build and start Mexer, the following command will do both.

```bash
docker compose --profile <profile> up --build -d
```