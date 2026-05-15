# Models Overview

Mexer's models are found in `Mexer_site/Mexer/models.py`.

Models are Django's term for elements of its Object-Relational Mapping (ORM) system. They are classes designed to map to tables in the database by having attributes equivalent to the columns of the table. Then rows of the table can be read into Django as instances of that Model class and computation can be done with those instances.

The models present here are from all of Mexer's connected databases, and as such the models related to datasets are read-only while models related to Mexer users are writable.

Read more in [Django's documentation](https://docs.djangoproject.com/en/5.0/topics/db/models/).

## Generation

> Note: The following will apply when model auto-generation goes into effect.

`models.py` is **auto-generated** as part of building Mexer. The models are sourced from a spreadsheet file within the `Mexer_site/internal_documents` directory, which must be kept up-to-date as the database changes.

`models.py` is not present in the Mexer repository following the introduction of auto-generation, but many aspects of development benefit from the file being present. To generate it locally, run the following command with Python installed:

```bash
python3 Mexer_site/devscripts/generate_models.py
```