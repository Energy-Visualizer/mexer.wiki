# Views <!-- omit in toc -->

## Views Overview <!-- omit in toc -->

Views are Django's term for functions that will return a HTTP response. These functions can then be associated with a URL so that when a user visits that URL, they get the returned HTTP response. The code for these is kept in `eviz_site/eviz/views/`. Views are associated with URLs in `eviz_site/eviz/urls.py`.

The views of Mexer are kept in various files in the views package `eviz_site/eviz/views`. These files are named after what functionality the views accomplish.

## Table of Contents <!-- omit in toc -->

- [visualizer.py](#visualizerpy)
  - [visualizer()](#visualizer)
  - [get\_plot()](#get_plot)
  - [get\_data()](#get_data)
- [user\_accounts.py](#user_accountspy)
  - [user\_signup()](#user_signup)
  - [verify\_email()](#verify_email)
  - [user\_login()](#user_login)
  - [user\_logout()](#user_logout)
  - [forgot\_password()](#forgot_password)
  - [reset\_password()](#reset_password)
- [history.py](#historypy)
  - [render\_history()](#render_history)
  - [delete\_history\_item()](#delete_history_item)
- [error\_pages.py](#error_pagespy)
  - [error\_400()](#error_400)
  - [error\_403()](#error_403)
  - [error\_404()](#error_404)
  - [error\_500()](#error_500)
  - [csrf\_failure()](#csrf_failure)
- [misc.py](#miscpy)
  - [index()](#index)
  - [about()](#about)
  - [plot\_stage()](#plot_stage)
  - [terms\_and\_conditions()](#terms_and_conditions)
  - [data\_info()](#data_info)
  - [matrix\_info()](#matrix_info)
  - [handle\_static()](#handle_static)

## List of Views <!-- omit in toc -->

### visualizer.py

#### visualizer()

Associated URL: `/visualizer/`

Gathers all the query-able information in the database and provides a page that allows users to construct a query and get a plot or the rows of data for that query. A user must be logged in to access this view. If they are not, but try to access it, they will be redirected to the login view (see the wrapper `login_required` above this view's declaration). Upon login there, they are brought back to the visualization page.

#### get_plot()

Associated URL: `/plot/`

An API view that will return the HTML of a plot as specified in the POST payload. It will check user permissions and clean the POST payload as is necessary. Certain cases will result in a plot *not* being the returned HTML:

- If the user is not allowed to view the data they requested. The returned HTML will be text explaining the problem and how to get access to the data.
- If the user's query does not result in any data coming from the database due to their being no data corespondent to the query. The returned HTML will be text explaining the problem.
- If the plot_type value is absent from the payload or not a supported plot. The returned HTML will be text explaining the problem.

Plotly plots must also make use of the Plotly JavaScript library, which this view does *not* give. For example, it is included once in the head section of the visualization page.

For example, the visualizer page uses HTMX and this view to swap in the requested plot's HTML into the page.

#### get_data()

Associated URL: `/data/`

An API view that will return a .csv or .xlsx file containing rows from the database for the POST payload provided in the HTTP request. It will check user permissions and clean the POST payload as necessary. The returned HTTP response will have the `text/csv` or `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` MIME type along with the Content-Disposition header set to `attachment; filename=____` so that it will automatically be downloaded as the given filename.

For example, the visualizer page uses this view to download data at a user's request.

### user_accounts.py

#### user_signup()

Associated URL: `/signup/`

Provides the page that users can use to signup for an account. It has two different behaviors, based on whether the HTTP request is a POST request or not.

##### Not POST <!-- omit in toc -->

Shows a page with a form to collect account information. Upon submission, the information provided in the form will be sent in a POST payload to this same page.

##### POST <!-- omit in toc -->

If the information provided in the POST payload is valid for creating an account, the information will be associated with a UUID, beginning the account creation process. The account information will be associated to this UUID in the Users database's eviz_emailauthcodes table. An email will be sent to the email provided in the form with a link to make a GET request with the UUID to the [verify_email()](#verify_email) view.

This view is the first step in the user setup process, finished by [verify_email()](#verify_email).

#### verify_email()

Associated URL: `/verify/`

Example usage: `/verify?code=XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`

If the request is a GET request, the view will search it for an attribute named "code". If this code is a UUID cooresponding to an account being set up, that account information will be retrieved from the database, the account will finishing being set up, and the respective row in the Users database's eviz_emailauthcodes table will be deleted.

This view is the second and final step in the user setup process. The previous step is done in [user_signup()](#user_signup).

#### user_login()

Associated URL: `/login/`

Shows a page where the user can enter their logon inforamtion and attempt to authenticate to the site.

##### POST <!-- omit in toc -->

Where the logon form data will be submitted. If the logon data is valid, i.e. has a respective account and correct password, then the user will be logged on. If the user was redirected to this page, they will go back to where they were trying to go.

##### GET <!-- omit in toc -->

Will return a page with a form for the user to enter their logon data. If the user was trying to go someone and got forced to this page to authenticate first, where they were trying to go will be rememebered to be used later. The path the user was trying to access is given in an attribute named "next" in the GET request.

#### user_logout()

Associated URL: `/logout/`

Logs out whichever user is currently logged on, if any.

#### forgot_password()

Associated URL: `/forgot-password`

##### GET <!-- omit in toc -->

Returns a page for a user to submit that they would like to reset the password for a given username. Passes this information as a POST request to this page.

##### POST <!-- omit in toc -->

Checks an attribute labeled "username" in the request payload and sees if the request matches a user in the Users database. If not, nothing happens. If there *is* a cooresponding user

1. A row is added to the "eviz_passrestcode" table in the database associating a UUID code to the respective user row in the "auth_user" table.
2. An email is sent to the respective email address containing a url to click with the associated UUID code.

Upon clicking, the user is sent to `/reset-password/` with a GET request containing the UUID code.

#### reset_password()

Associated URL: `/reset-password/`

##### GET <!-- omit in toc -->

Gets an attribute named "code" from the query string. Then returns a form for a user to submit their new password choice. The code found (or not) is embedded in the form. Submitting the form sends a POST request to this page.

##### POST <!-- omit in toc -->

Gets 3 pieces of information from the POST payload:

- password1
- password2
- code

Checks if the passwords are valid according to `valid_passwords` in `utils/misc.py`. If not, returns the page with a message that the passwords were invalid.

If passwords pass the check, the table "eviz_passresetcode" is checked for a row with a coorespoding code value. If found, the user associated with the code's password is changed and the row is deleted from "eviz_passresetcode". If not found, an error 400 (bad request) is returned.

### history.py

#### render_history()

Associated URL: `/history/`

Processes the user's history data (stored in a cookie) and returns the HTML code of self-sufficient buttons to repeat a previous query when clicked. These buttons *are meant* to be used on the visualizer page. 

#### delete_history_item()

Associated URL: `/delete-history-item/`

*If the request is post* an "index" value is looked for in the payload. If the index is valid, i.e. can be used to index the user history and get an entry, that entry in the history is deleted and the history cookie updated accordingly.

On error or not post request, returns a 400.

### error_pages.py

Associated URL: None. These "views" are meant to be called within other views to deliver when an error happens.

All the error pages do roughly the same thing: return a HTTP response with a certain error code and a page corresponding to the error.

Unlike other views, these functions take an extra parameters for the exception or reason that these error occured, which will be logged. This parameter is required.

error_500() does *not* take this extra parameter. Whatever internal error happend will already be logged internally.

#### error_400()

Returns an HTTP "bad request".

#### error_403()

Returns an HTTP "forbidden".

#### error_404()

Returns an HTTP "not found".

#### error_500()

Returns an HTTP "internal server error".

Does *not* take an extra parameter for an exception / reason like the other error views.

#### csrf_failure()

Returns an HTTP 403 -- "forbidden".

### misc.py

#### index()

Associated URL: `/`

This is the home site that is delivered when a user visits the base URL. It simply returns the HTML for the page (`eviz_site/templates/index.html`). The only dynamic element is in the toolbar, which will have different options based on whether the user is logged in or not.

#### about()

Associated URL: `/about/`

Returns the about page, which contains information about the project.

#### plot_stage()

Associated URL: `/plot-stage/`

Returns a page that is mostly blank except for some JavaScript in the head section. This page is meant to be used for putting a plot in a separate window. The window can visit this page to have a blank canvas for putting the plot HTML into, while also having all necessary JS libraries to run the various plots.

#### terms_and_conditions()

Associated URL: `/terms_and_conditions/`

Returns the terms and conditions page, which contains information about how the site collects and uses data. This is the page in which any GDPR accouncements should be made.

#### data_info()

Associated URL: `/data-info/`

Collects the information about the datasets available to query from the database and returns a page that displays the datasets' names and descriptions to inform users.

#### matrix_info()

Associated URL: `/matrix-info/`

Collects the information about the matricies available and returns a page that displays the matricies' names and descriptions to inform users.

#### handle_static()

Associated URL: Anything that starts with "static". Regex: `static/(.*/[^(\.)]*\..*)`

This is the view that handles delivering all static files. Django's static delivery system relies on having a seperate static deliverer, so this was created to easily have the site and static files all in the same Django webserver.

Read more on [Django's built in static system](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://docs.djangoproject.com/en/5.0/howto/static-files/&ved=2ahUKEwj41P7bn-OHAxXypokEHYDIBusQFnoECBgQAQ&usg=AOvVaw3vW-ub-xgAgExPA-XTIQj4).

> ↗ Area for improvement: Just have the NGINX web server serve the static files. As of Summer 2024 Development, Professor Chris Wierenga manages the NGINX install, so he will have to be contacted.

This view looks at what file was requested and returns an HTTP response of that file with the correct MIME type.

If the file was not found or the content type could not be figured out, a 404 (not found) is returned.
