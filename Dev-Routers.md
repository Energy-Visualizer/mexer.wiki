# Database Routers

Routers are Django's term for a class that controls which database is used in certain scenarios. Read more in the [Django docs](https://docs.djangoproject.com/en/5.0/topics/db/multi-db/#topics-db-multi-db-routing).

Mexer's router is found in `Mexer_site/Mexer/routers.py`. It is responsible for detecting when a [[model|Dev-Models]] for the user system is being used and rerouting the operation being done to the Users database.
