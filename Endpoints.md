## Backend API Endpoints
These endpoints cover working with cubeupload's backend API.

|Endpoint            |Verb    |Permissions  |Notes
|--------------------|--------|-------------|-----
|albums              |GET     |A, M, U      |Get a paginated list of albums
|albums              |POST    |A, M, U      |Create a new album object in DB and return it
|album/:id           |GET     |A, M, U      |Get detailed info about an album by ID
|album/:id           |PUT     |A, M, U      |Update database fields by album ID
|album/:id           |DELETE  |A, M, U      |Delete an album by ID
|auth                |POST    |A, M, U      |Send a username & password to receive a web token (probably?)
|auth/check          |GET     |A, M, U      |Check whether the supplied auth token is valid
|bans                |GET     |A, M         |Get a paginated list of ban entries
|bans                |POST    |A, M         |Create a new ban object in DB and return it
|ban/:id             |GET     |A, M         |Get detailed info about the requested ban ID
|ban/:id             |PUT     |A, M         |Update database fields by ban ID
|ban/:id             |DELETE  |A            |Delete a ban by ID
|images              |GET     |A, M, U      |Get a paginated list of uploaded images 
|image/:id           |GET     |A, M, U      |Get detailed info about the requested image ID
|image/:id           |PUT     |A, M, U      |Update database fields by image ID
|image/:id           |DELETE  |A, M, U      |Delete an image by ID
|messages            |GET     |A, M         |Get a paginated list of messages
|messages            |POST    |A, M, U      |Create a message object in DB and return it
|message/:id         |GET     |A, M         |Get detailed info about the requested message ID
|message/:id         |PUT     |A, M         |Update database fields by message ID
|message/:id         |DELETE  |A            |Delete a message by ID.
|sessions            |GET     |A            |Get a paginated list of current user sessions
|session/:id         |GET     |A            |Get detailed information about the requested session ID
|session/:id         |DELETE  |A            |Delete a session by ID. This will log the user off.
|tranlog             |GET     |A, M         |Get a paginated list of transaction log messages
|tranlog/:id         |GET     |A, M         |Get detailed info about the requested transaction log ID
|uploads             |GET     |U            |Get a list of uploads in progress for the current user
|upload/check/:ticket|GET     |A, M, U      |Check the status of an upload ticket
|upload/stage        |GET     |A, M, U      |Obtain an upload ticket from the API.
|upload/:ticket      |POST    |A, M, U      |Send multipart/form-data to upload an image.
|users               |GET     |A, M         |Get a paginated list of users
|user/:id            |GET     |A, M, U      |Get detailed info about the requested user ID
|user/:id            |PUT     |A, M, U      |Update database fields by user ID
|user/:id            |DELETE  |A            |Delete a user by ID. Also deletes all related models (images, albums etc)

## Permissions

|Role      |Flag      |Description
|----------|----------|-----------
|Admin     |A         |Administrator of the service. Can manage aspects of the service itself.
|Moderator |M         |Content moderator. Can delete images and hand out service bans.
|User      |U         |Service user. Can manage own objects.