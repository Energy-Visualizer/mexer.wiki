# Files Structure / Where Stuff Is

## Structure Graph

```mermaid
graph TD;
root[eviz-root/] --> documents/
root --> eviz_site/
root --> dockerfile

eviz_site/ --> eviz_in[eviz/]
eviz_site/ --> eviz_site_in[eviz_site/]
eviz_site/ --> internal_resources/
eviz_site/ --> static/
eviz_site/ --> templates/
eviz_site/ --> utils/

eviz_in --> views/

eviz_site_in --> settings.py
eviz_site_in --> site_urls[urls.py]
```

## Deeper Graphs

### \<eviz-root>/eviz_site/eviz/

```mermaid
graph TD;
eviz/ --> views/
eviz/ --> admin.py
eviz/ --> apps.py
eviz/ --> forms.py
eviz/ --> models.py
eviz/ --> old_views.py
eviz/ --> routers.py
eviz/ --> tests.py
eviz/ --> urls.py
```

### \<eviz-root>/eviz_site/static/

```mermaid
graph TD;
static/ --> admin/
static/ --> css/
static/ --> images/
static/ --> js/
```

### \<eviz-root>/eviz_site/utils/

```mermaid
graph TD;
utils/ --> data.py
utils/ --> history.py
utils/ --> logging.py
utils/ --> matrix.py
utils/ --> misc.py
utils/ --> sankey.py
utils/ --> translator.py
utils/ --> xy_plot.py
```

## Important Sections

### `<eviz-root>/eviz_site/eviz/`

This directory contains all the Mexer application realted functionality.

### `<eviz-root>/eviz_site/eviz/views/`

This directory contains all the views for Mexer. See Wiki page [[Dev-Views]].

### `<eviz-root>/eviz_site/eviz_site/`

This directory contains all the meta and setup information for the Mexer application.

### `<eviz-root>/eviz_site/static/`

This directory contains all the static files (not HTML, those are kept in the templates directory).

There is an inner `admin/` directory containing all the admin page static files.

### `<eviz-root>/eviz_site/templates/`

This directory contains all the HTML templates.

### `<eviz-root>/eviz_site/utils/`

This directory contains all the utility functions that have been written for working with Mexer.
