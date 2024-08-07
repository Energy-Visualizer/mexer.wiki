# Utils Overview

The utils folder contains a collection of helper function designed to manage various utility function. The code fo these is kept in `eviz_site/utils`

## List of Utils

### data.py

The functions in `data.py` are responsible for the data extraction for the databases and and transforming query data into appropriate format for use within the application. The main functions facilitate translating user query inputs into database queries and then extracting and formatting the data from the database.

#### `_get_database_target`()

It determines the appropriate database and model based on the query parameters. It extracts the dataset and plot type from the query. Based on these values, it selects which model and database to use.

#### `_query_database`()

Checks if the specified database is valid. If valid, queries the specified database with the given parameters and retrieves the specified values.

#### `_valid_database`()

Checks if the specified database name exists in the `DATABASES` dictionary defined in Django settings.

#### get_dataframe()

Retrieves data from the specified database and model based on the query parameters and select the specified columns. Executes the query and reads the result into a pandas DataFrame and returns the it as raw data.

#### get_translated_dataframe()

Calls `get_dataframe` to get the raw data. Uses a `Translator` object to translate specific columns to the DataFrame into human readable values and returns the translated data as a pandas DataFrame.

#### get_csv_from_query()

Calls `get_translated_dataframe` to get the translated DataFrame and returns it as a CSV file.

#### get_excel_from_query()

Calls `get_translated_dataframe` to get the translated DataFrame and returns it as an Excel file.

#### shape_post_request()

Cleans the payload by removing unnecessary fields like CSRF tokens. Converts single-item lists to their single values. Extracts and returns the plot type and database target if specified.

#### translate_query()

Uses a `Translator` object to translate each part of the query into corresponding database fields. Handles lists and ranges appropriately, and translates boolean fields separately. Translates user's query into a database-ready query by converting the query parameters into the appropriate database field names and formats

### history.py

The functions in `history.py` are responsible for managing user's plotting history. A user's plotting history is presented as queues of dictionary, where each dictionaries contains the details of a previous query. The queue (which is a list treated as a queue) stores a maximum of `MAX_HISTORY` number of pervious queries. These functions help in retrieving, updating and displaying the user's history plot.

#### get_user_history()

This function gets serialized users plot history from cookies, deserializes using pickle and returns it. If no history item, returns an empty list.
Example usage: user_history = get_user_history(request)

#### update_user_history()

This function retrieves the current user history, updates it with a new plot query and serializes the updated history. It ensure the maximum number of history item in the user history list does not exceed the 'MAX_HISTORY' limit and moves the most recent history to the top.

#### get_history_html()

It generates HTML for displaying history items as buttons that can be used to re-plot the previous queries. Each history item includes a plot button and a delete button. If no history is available, it displays a message.

Example usage: history_html = get_history_html(user_history)

### logging.py:

The `logging.py` file includes function related to logging within the application. It is designed to provide developers with a centralized logger for logging various messages.

#### LOGGER

Initializes a logger using Python's native logging system. This logger is used throughout the Mexer application.

Example Usage: LOGGER.info("Matrix visualization made")

### matrix.py:

The functions in `matrix.py` are responsible for managing matrices. It provides functionalites for fetching matriecs from the database, handling special RUVY matrices, and visualizing these matrices as heatmaps. The matrices are represented by `scipy`'s sparse `coo_matrx` format.

#### get_matrix()

Uses the `_query_database` function to fetch matrix data(rows, columns, values) form the database. Retrieves the dimensions for the matrix then constructs and returns a sparse `coo_matrix` using the fetched data and the matrix dimesions

#### get_ruvy_matrix()

Fetches and constructs a special RUVY matrix along with its matrix names based on the specified query using `coo_matrix`.

#### visualize_matrix()

Uses the `Translator` to get the correct database translations. Maps IndexID to their orders form the `Index` model. It creates a DataFrame using the matrix data nad translated indexes. It then constructs an Altair heatmap chart based ont he DataFrame. If the coloring method is 'ruvy' and matrix names are provided, it includes matrix names in the DataFrame and the tooltip. This is for the purposing of coloring each cell.

### misc.py:

The `misc.py` file contains miscellaneous utility functiosn for the Mexer project.

#### time_view()

Times how long it takes to deliver a view.
Example Usage: @time_view

#### Silent()

It silences stdout and sterr within a context blosck. It implements the Singleton pattern to ensure only one instance. Redirects `sys.stdout` and `sys.stderr` to `/dev/null` when entering the context. Restores the original `sys.stdout` and `sys.stderr` when exiting the context.

#### new_email_code()

It generates a unique code using `uuid4`. Serializes account information using `pickle`. It then saves the code and account information in the `EmailAuthCode` model.

#### new_reset_code()

This function generates a unique code using `uuid4`. IT then saves the code and user in the `PassResetCode` model.

#### valid_passwords()

Checks if both passwords are strings and match. It ensures the password is at least 8 characters long. It also ensures the password contains at least one number and one uppercase letter.

#### iea_valid()

Checks if the dataset in the query is part of the `IEA_TABLE`, which marks which tables are free-access and which are IEA-only. If the data is proprietary, ensures the user is authenticated and has the `eviz.get_iea` permission.

#### get_plot_title()

This function generates a descriptive title for a plot on a query. It extracts information form the query, excluding specified parameters. It then constructs a title string by concatenating relevant query parameters.

### sankey.py:

The `sankey.py` file contains functions for creating Sankey diagrams. It retrieves and processes data to render a Sankey diagram using the `SanKEY.js` library. It includes utility function for color retrieval and node information management.

#### `_get_sankey_color`()

This function retrieves the color associated with a node for the Sankey diagram. It searches the `SANKEY_COLORS` dictionary for a color matching the `node_name`.

#### `_get_sankey_node_info`()

Retrieves or creates information for a Sankey node, including its index and column. It translates the label using `translator`. Checks if the label information is already recorded. If not, adds the label to the appropriate column and updates the index.

#### get_sankey

Retrieves data for rendering a Sankey diagram based on a query. It updates the query to include the necessary matrices. Queries the database to get data for the RUVY matrices. Processes the data to determine the correct column and index of each node. Creates links between nodes and assigns colors. It then converts data to JSON for rendering.

### translator.py:

The `translator.py` file handles the translation between human-readable forms and numerical database forms for PSUT (Physical Supply-Use Table) Values. It leverages in-memory caching to improve efficiency by storing translation data as dictionaries. This avoids repetitive database queries and minimizes memory usage. The file includes mechanisms for caching, loading translations, and providing translated values for various attributes.

#### `__load_bidict`()

It loads a biderectional dictionary (`bidict`) of translations for a specific model if not already loaded. This dictionary allows for quick translation between human-readable names and their corresponding IDs.

#### `__load_and_cache`()

It loads and caches translations for a specific model. This involves fetching data from the database and storing it in a bidirectional dictionary.

#### `_translate`()

It translates a value between its ID and name for a given model using the loaded bidict.

#### `[column_name]_translate`()

Translates a specific column_name value.

#### includesNEU_translate()

Translates a boolean column_name value to an integer.

#### get_all()

Retrieves all possible values for a given attribute.

#### `__fetch_public_datasets`()

Retrieves and caches a list of public datasets.

#### `__fetch_admin_datasets`()

Retrieves and combines datasets from both the default and sanbox datasets, adding a prefix to sanbox datasets.

#### get_includesNEUs()

Retrieves possible values for the `incluesNEUs` attribute.

#### get_all_available()

Gets all available values for a given attribute from the PSUT model.

### xy_plot.py:

The `xy_plot.py` files contains functions for creating the XY plots using Plotly based on various input parameters and query results. It uses Plotly Express and Plotly Graph Objects to create interactive and customizable visualizations.

#### get_xy()

Generates a line plot based on the given efficiency metric and query parameters. It creates a list of fields to include in the query, including default fields and additional fields like `color_by`, `line_by` and `facet_by`. Converts the `Year` column to datetime format and sorts the data. Uses Plotly Express to create a line plot. Sets the y-axis based on the `energy_type` and updates teh layout with customized axis lines and overall plot appearance.
