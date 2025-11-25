# Testing

Mexer leverages the Django testing suite and is tailored to the local database. For this reason, testing should only be done when running locally.

## Running Tests

Tests can be executed with Django through `manage.py` and the `--keepdb` flag. For example

```bash
docker exec -it mexer python3 manage.py test --keepdb utils.tests.data_tests.DataTests
```

The beginning `docker exec -it mexer python3 manage.py test --keepdb` can be aliases for ease of use.

## Writing Tests

New tests can be added by modifying an existing test file or adding a new file to a `tests` directory. For example, the tests for `utils` exists in `utils/tests/`.

The data for the test can be added in `Mexer_site/postgres/seeds/`. Each `sql` "seed" file in this directory will be added in order. Any new data for tests can be added to an existing file, if appropriate, or added into a new file.

To apply changes of the seed files, run `docker compose down -v` to clear the Postgres data volume and `docker compose up -d` to restart Mexer.