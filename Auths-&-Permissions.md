## Authentication

All API requests (apart from login) require an authenticated JSON Web Token. Supplying a valid username (or email address) & password will return a web token which can be used for all future API transactions.

If calls are made to API endpoints without a valid web token, the API will return the `403 Forbidden` HTTP status.

## Authorisation

For each API call, the web token is matched against the user's database record and permission level. If the user is authenticated but isn't authorised to carry out a particular action, the API will return a `403 Forbidden` HTTP status.

## Permissions

The general rule of thumb is that a regular user can create, read, update and delete any objects they have created. Users cannot delete themselves.

Permissions are implemented in the API through the use of Lumen's `Gate()` facade. Where a user is the owner of an object (the user_id field matches the user's ID), the user can carry out that action.

Admins and moderators have special abilities which allow them to perform CRUD operations on certain models also. See the Endpoints wiki page for more info.