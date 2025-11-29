# Mexer Database Management

Mexer uses three databases:

- MexerDB, the main database with all live and working datasets
- SandboxDB, the development database with all datasets that are "under construction"
- Users, the database containing all information about Mexer's users

MexerDB and SandboxDB are read-only databases as far as the site is concerned. The site will make changes to Users, though.

## Managing the Databases With Django

> ⓘ This information is really only pertinent to the Users database, since the other databases are read only for the site

Django provides a way of updating table schema in a database through its "migration" system. Migrations are only necessary when user related [[models|Dev-Models]] are changed. Read more about migrations in the [Django docs](https://docs.djangoproject.com/en/5.0/topics/migrations/).

Migration for Mexer consists of the following commands:

```bash
python3 Mexer_site/manage.py makemigrations
python3 Mexer_site/manage.py migrate --database users
```

Again, migrations *only need to be performed* when models for the *Users* database change.
