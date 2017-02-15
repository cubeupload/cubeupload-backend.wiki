## Data Models

Data types are Eloquent types.

### User
A user account registered to the service.

**Database fields**

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|username            |string         |Username. Can be used for login.
|email               |string         |Email address. Nullable. Can be used for login.
|password            |string         |Password hash.
|registration_ip     |ipAddress      |IP address at the point of registration.
|access_level        |tinyInt        |Access level. 1 = User, 5 = Mod, 9 = Admin
|metadata            |string         |JSON string of metadata such as settings and IP addresses.
|**rememberToken**   |string         |**Remember token field, to be researched**
|created_at          |datetime       |Date the user was created.
|updated_at          |datetime       |Date of the last update to the user's record.  

          