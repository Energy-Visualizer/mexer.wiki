# Models Overview

Mexer's models are found in `Mexer_site/Mexer/models.py`.

Models are Django's term for elements of its Object-Relational Mapping (ORM) system. They are classes designed to map to tables in the database by having attributes equivalent to the columns of the table. Then rows of the table can be read into Django as instances of that Model class and computation can be done with those instances.

The models present here are from all of Mexer's connected databases, and as such the models related to datasets are read-only while models related to Mexer users are writable.

Read more in [Django's documentation](https://docs.djangoproject.com/en/5.0/topics/db/models/).