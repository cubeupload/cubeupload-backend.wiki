## Backend API Endpoints
These endpoints cover working with cubeupload's backend API.

|Endpoint            |Verb    |Permissions  |Notes
|--------------------|--------|-------------|-----
|albums              |GET     |A, M, U      |Get a paginated list of albums
|albums              |POST    |A, M, U      |Create a new album object in DB and return it
|albums/:id          |GET     |A, M, U      |Get detailed info about an album by ID
|albums/:id          |PUT     |A, M, U      |Update database fields by album ID
|albums/:id          |DELETE  |A, M, U      |Delete an album by ID
|auth                |POST    |A, M, U      |Send a username & password to receive a web token (probably?)
|auth/check          |GET     |A, M, U      |Check whether the supplied auth token is valid
|bans                |GET     |A, M         |Get a paginated list of ban entries
|bans                |POST    |A, M         |Create a new ban object in DB and return it
|bans/:id            |GET     |A, M         |Get detailed info about the requested ban ID
|bans/:id            |PUT     |A, M         |Update database fields by ban ID
|bans/:id            |DELETE  |A            |Delete a ban by ID
|images              |GET     |A, M, U      |Get a paginated list of uploaded images 
|images/:id          |GET     |A, M, U      |Get detailed info about the requested image ID
|images/:id          |PUT     |A, M, U      |Update database fields by image ID
|images/:id          |DELETE  |A, M, U      |Delete an image by ID
|messages            |GET     |A, M         |Get a paginated list of messages
|messages            |POST    |A, M, U      |Create a message object in DB and return it
|messages/:id        |GET     |A, M         |Get detailed info about the requested message ID
|messages/:id        |PUT     |A, M         |Update database fields by message ID
|messages/:id        |DELETE  |A            |Delete a message by ID.
|sessions            |GET     |A            |Get a paginated list of current user sessions
|sessions/:id        |GET     |A            |Get detailed information about the requested session ID
|sessions/:id        |DELETE  |A            |Delete a session by ID. This will log the user off.
|tranlog             |GET     |A, M         |Get a paginated list of transaction log messages
|tranlog/:id         |GET     |A, M         |Get detailed info about the requested transaction log ID
|upload              |POST    |A, M, U      |Upload an image (multipart/form-data)
|users               |GET     |A, M         |Get a paginated list of users
|users/:id           |GET     |A, M, U      |Get detailed info about the requested user ID
|users/:id           |PUT     |A, M, U      |Update database fields by user ID
|users/:id           |DELETE  |A            |Delete a user by ID. Also deletes all related models (images, albums etc)

## Permissions

|Role      |Flag      |Description
|----------|----------|-----------
|Admin     |A         |Administrator of the service. Can manage aspects of the service itself.
|Moderator |M         |Content moderator. Can delete images and hand out service bans.
|User      |U         |Service user. Can manage own objects.