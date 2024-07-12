# Views Overview

Views are Django's term for functions that will return a HTTP response. These functions can then be associated with a URL so that when a user visits that URL, they get the returned HTTP response. The code for these is kept in `eviz_site/eviz/views.py`. Views are associated with URLs in `eviz_site/eviz/urls.py`.

# List of Views

## index()

Associated URL: `/`

This is the home site that is delivered when a user visits the base URL. It simply returns the HTML for the page (`eviz_site/templates/index.html`). The only dynamic element is in the toolbar, which will have different options based on whether the user is logged in or not.

## get_data()

Associated URL: `/data/`

An API view that will return a .csv or .xlsx file containing rows from the database for the POST payload provided in the HTTP request. It will check user permissions and clean the POST payload as necessary. The returned HTTP response will have the `text/csv` or `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` MIME type along with the Content-Disposition header set to `attachment; filename=____` so that it will automatically be downloaded as the given filename.

For example, the visualizer page uses this view to download data at a user's request.

## get_plot()

Associated URL: `/plot/`

An API view that will return the HTML of a plot as specified in the POST payload. It will check user permissions and clean the POST payload as is necessary. Certain cases will result in a plot *not* being the returned HTML:

* If the user is not allowed to view the data they requested. The returned HTML will be text explaining the problem and how to get access to the data.
* If the user's query does not result in any data coming from the database due to their being no data corespondent to the query. The returned HTML will be text explaining the problem.
* If the plot_type value is absent from the payload or not a supported plot. The returned HTML will be text explaining the problem.

Plotly plots must also make use of the Plotly JavaScript library, which this view does *not* give. For example, it is included once in the head section of the visualization page.

For example, the visualizer page uses HTMX and this view to swap in the requested plot's HTML into the page.

## render_history()

Associated URL: `/history/`

Processes the user's history data (stored in a cookie) and returns the HTML code of self-sufficient buttons to repeat a previous query when clicked. These buttons *are meant* to be used on the visualizer page. 

## visualizer()

Associated URL: `/visualizer/`

Gathers all the query-able information in the database and provides a page that allows users to construct a query and get a plot or the rows of data for that query. A user must be logged in to access this view. If they are not, but try to access it, they will be redirected to the login view (see the wrapper `login_required` above this view's declaration). Upon login there, they are brought back to the visualization page.

## about()

Associated URL: `/about/`

Returns the about page, which contains information about the project.

## terms_and_conditions()

Associated URL: `/terms_and_conditions/`

Returns the terms and conditions page, which contains information about how the site collects and uses data. This is the page in which any GDPR accouncements should be made.

## data_info()

Associated URL: `/data-info/`

Collects the information about the datasets available to query from the database and returns a page that displays the datasets' names and descriptions to inform users.

## user_signup()

Associated URL: `/signup/`

Provides the page that users can use to signup for an account. It has two different behaviors, based on whether the HTTP request is a POST request or not.

### Not POST

Shows a page with a form to collect account information. Upon submission, the information provided in the form will be sent in a POST payload to this same page.

### POST

If the information provided in the POST payload is valid for creating an account, the information will be associated with a UUID, beginning the account creation process. The account information will be associated to this UUID in the Users database's eviz_emailauthcodes table. An email will be sent to the email provided in the form with a link to make a GET request with the UUID to the [verify_email()](#verify_email) view.

This view is the first step in the user setup process, finished by [verify_email()](#verify_email).

## verify_email()

Associated URL: `/verify/`

Example usage: `/verify?code=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

If the request is a GET request, the view will search it for an attribute named "code". If this code is a UUID cooresponding to an account being set up, that account information will be retrieved from the database, the account will finishing being set up, and the respective row in the Users database's eviz_emailauthcodes table will be deleted.

This view is the second and final step in the user setup process. The previous step is done in [user_signup()](#user_signup).

## user_login()

Associated URL: `/login/`

Shows a page where the user can enter their logon inforamtion and attempt to authenticate to the site.

### POST

Where the logon form data will be submitted. If the logon data is valid, i.e. has a respective account and correct password, then the user will be logged on. If the user was redirected to this page, they will go back to where they were trying to go.

### GET

Will return a page with a form for the user to enter their logon data. If the user was trying to go someone and got forced to this page to authenticate first, where they were trying to go will be rememebered to be used later. The path the user was trying to access is given in an attribute named "next" in the GET request.

## user_logout()

Associated URL: `/logout/`

Logs out whichever user is currently logged on, if any.
