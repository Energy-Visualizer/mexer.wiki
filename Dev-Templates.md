# Templates Overview

##

## about.html

## signup.html

The `signup.html` template is designed to give the terms and conditions to give the terms and conditions of the Mexer website, ensuring users and enforced about data collection, privacy practices, and scurity measures.

## terms_and_conditions.html:

The `terms_and_conditions.html` is designed to give the terms and conditions of the Mexer website, ensuring users are enforced about data collection, privacy practices, and security measures.

## test.html

The `test.html` is designed to present PSUT data with dynamic content insertion, error handling and structured lists for each matrix (R,U,V,Y).

## verify_explain.html

The `verify_explain.html` outlines a simple sign-up confirmation page with a top navigation bar, a decorative SVG, and centered instructions for the user to check their email for account activation steps.

## visualizer.html

The `visualizer.html` template is a comprehensive HTML file designed for the Mexer Visualizer, which allows users to interact with and visualize energy-related data through various forms and plotting options

#### Head Section

CSS Stylesheets: Links to internal and external CSS files for styling, including `toolbar.css`, `visualizer.css`, and `SanKEY_styles.css`. It also includes a link to Font Awesome for icon usage.

External Libraries: Includes HTMX, Plotly, and Vega/Vega-Lite/Vega-Embed

Internal JS: Links to an internal JavaScript file `visualizer.js` and makes the `downloadSankey` and `createSankey` functions form `plotutil.js` available globally.

#### Body Section

##### Main Form:

Query Section: Contains various dropdowns and input fields to allow the user to specify their query parameters including, Dataset, Versions, Country, Method, Energy Type, Last Stage, Include NEU, Product Aggregation, Industry Aggregation,

Plotting Setting Section: contains options for setting up the visualization.
