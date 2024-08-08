# How URLs are Setup

URL information is kept in two files:

- `eviz_site/eviz_site/urls.py`
- `eviz_site/eviz/urls.py`

The former in `eviz_site/` contains meta URL inforamtion and is the first table visited to resolve a URL. It is commonly used to route to the URL tables for different Django apps (Django's term for some modules of Django code). For the Mexer project, there are two entries here, one leading to the URL list in `eviz/urls.py` and one leading to the admin page.

The latter in `eviz/` contains the main URL list for the Mexer project. The list contains entries that link the URL without the domain, like `login/`, to a [[view|Dev-Views]]. The `name` attribute defines a name to be used in reverse lookups. This allows the project to internally have speical names for it's URLs. These names are especially used in the project's HTML code.
