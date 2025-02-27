# Static Files

Static files in Mexer are kept in the `Mexer_site/static` directory, which itself 
is broken into `admin`, `css`, `images`, and `js` directories.

Note there is *no* `html` directory because HTML is used as Django templates and 
is kept instead in `Mexer_site/templates`.

Due to initial project constraints, the static file delivery system is not Django's 
native system. The logic for sending static files is kept in `Mexer/views/misc.py` 
in `handle_static()`. This function is invoked when Django's URL system detects 
and unhandled case that looks like the client is request a file path. The requested file path 
is then sent to `handle_static()`, which looks for the file in the project's static directory 
and applies the proper MIME type. The file is finally returned as a Django `HttpResponse`.

> A future endeavour could be to migrate this system to Django's native static file 
delivery system.
