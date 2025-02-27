# Admin

The admin page is available at `<url>/admin`. E.g. `mexer.site/admin`.

## Function

The admin page enables certain admin, or staff, users to make administrative changes 
to the Mexer project. The main function offered is to mass-grant or -revoke IEA 
data privileges. This code extends Django's native administrative system.

## Code 

The code for managing the management page (manage-ception!) is in `Mexer/admin.py`. 
`allow_iea()` and `remove_iea()` process a group of users given to the functions by 
Django's native administrative system.

A new administrator representation is made with the `IEAAdmin` class. This representation 
includes the ability to run `allow_iea()` and `remove_iea()` and will show a custom view of 
user attributes to administrators visiting the admin page.

## Provisioning Admins

New admins for Mexer should be given the Mexer->user permissions, which can be done by 

1. Logging in on an admin account that already has permissions. "mexer_admin" is the ultimate 
super user if nothing else can be used. Its credentials can be found on the Mexer server.
2. Find the new admin user in the list under "Mexer" -> "Users". Note that "mexer_admin" will 
see two users lists, for this process go to "Mexer" -> "Users".
3. Under "User permissions", add "Mexer | user | \*", where '\*' means all. This should be four (4) 
permissions.

