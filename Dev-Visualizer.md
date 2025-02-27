# Visualizer

At the core of Mexer is the visualizer system. Accordingly, the code for this system 
is broken up and strewn throughout the codebase. All of the logic consolidates, though, 
in `Mexer/visualizer.py`.

There are six (6) functions present:

## Main Functions

### visualizer()

The view by which Django displays the visualizer page. Processes options to show 
by information present in the database and selects default choices. This is then rendered 
using the `visualizer.html` template.

### get_plot()

Processes a request for a plot, processes and shapes the request to be used, and 
ushers the processed information to one of the [HTML generator](#HTML-Generators) functions. 
That HTML is then checked for errors and if any are found, an appropriate error message 
is returned. Errors are represented by the `plot_div` variable, which is the HTML accumulator, 
starting exactly with "Error".

If the HTML from the generator is good, then script tags are added to call functions on 
the client side, and the generated HTML is returned.

### get_data()

Processes a request for data. Currently, only the CSV format is supported. Certain query options, 
like whether the request is for PSUT or Agg Eta data, is taken into account and respective options 
are passed to `get_csv_from_query()`, which does most of the heavy lifting by creating the CSV. 
That CSV is then sent to the client.

## HTML Generators

The three HTML generators are as follows. They all take the same approach of taking as 
a parameter a plot request from the website, processing it for plot specific information, 
generating the HTML, and adding extra attributes, like a title.

### get_sankey_html()

### get_xy_html()

### get_matrix_html()

