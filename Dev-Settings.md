# Settings

Most site settings are managed in `Mexer_site/Mexer_meta/settings.py`.

This file includes many settings for the Django application to run, along with some customizable settings for Mexer. The following is a list of frequently visited or otherwise important settings.

## ⚠ IEA Approved Only Tables

**Perhaps the most important setting legally speaking**. This controls which datasets will be blocked for users that are not IEA approved. The entries need to be the *exact* names of the datasets as they appear in the "Dataset" column of the "Dataset" table in MexerDB.

## Allowed Hosts

The variable `ALLOWED_HOSTS` contains all the host IPs or domains that are allowed to serve the application.

This shouldn't need to be changed if the project design is kept, i.e. the Django app is behind NGINX on the same machine. Right now, it just has the loopback address to be the allowed host because Django will receive requests from NGINX (same machine) in the project design.

## Databases

The variable `DATABASES` contains all the information about what databases are available and how to reach them.

## CSRF Trusted Origins

The variable `CSRF_TRUSTED_ORIGINS` controls which domains are allowed to send valid CSRF tokens for more secure requests.

If a domain is not approved by being present in this list, many forms on the site will not work.

## Sandbox Prefix

Datasets and versions from SandboxDB are prefixed in the query menu to designate that they are sandbox items. The variable `SANDBOX_PREFIX` will set what that prefix is.
