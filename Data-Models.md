# Data Models

Data types are Eloquent types.

## User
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
|remember_token      |string         |Remember token field. **Check if necessary for JWT.**
|created_at          |datetime       |Date the user was created.
|updated_at          |datetime       |Date of the last update to the user's record.  


**Methods**

|Method             |Notes
|-------------------|-----
|isModerator()      |Returns true if the user has moderator capabilities.
|isAdmin()          |Returns true if the user has administrator capabilities.


**Relationships**

|Method             |Type         |Model
|-------------------|-------------|-----
|albums()           |hasMany      |[Album](#album)
|images()           |hasMany      |[Image](#image)
|abuse_reports()    |hasMany      |[AbuseReport](#abuse-report)
|bans()             |hasMany      |[Ban](#ban)
|messages()         |hasMany      |[Message](#message)
|transactions()     |hasMany      |[Transaction](#message)
|creator()          |belongsTo    |[User](#user)


## Album

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|creator_id          |int            |ID of the user who created the album.
|name                |string         |Name of the album.
|slug                |string         |Name of the album but URL friendly.
|description         |string         |Description text of the album.
|created_at          |datetime       |Date the user was created.
|updated_at          |datetime       |Date of the last update to the user's record.  

**Methods**

_None_

**Relationships**

|Method             |Type         |Model
|-------------------|-------------|-----
|images()           |hasMany      |[Image](#image)
|creator()          |belongsTo    |[User](#user)


### Image

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|creator_id          |int            |ID of the user who created the image.
|album_id            |int            |ID of the album this image belongs to.
|name                |string         |Name of the image.
|description         |string         |Description text of the image.
|created_at          |datetime       |Date the user was created.
|updated_at          |datetime       |Date of the last update to the user's record.  


### Ban

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|creator_id          |int            |ID of the user who issued the ban.
|reason              |string         |Reason shown to the user or IP
|notes               |string         |Internal notes for reference
|type                |enum           |The type of entity the ban applies to (ip or user).
|recipient_id        |int            |The ID of the user the ban applies to.
|banned_ip           |string         |The IP address the ban applies to.
|created_at          |datetime       |Date the user was created.
|updated_at          |datetime       |Date of the last update to the user's record.  


### Message

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|creator_id          |int            |ID of the user who created the message (if not anonymous).
|title               |string         |Title of the message
|text                |string         |Text of the message.
|status              |enum           |Status of the message, unread or read.
|created_at          |datetime       |Date the record was created.
|updated_at          |datetime       |Date of the last update to the record.  


### AbuseReport

|Field               |Type           |Purpose
|--------------------|---------------|-------
|id                  |int            |Unique identifier
|creator_id          |int            |ID of the user who raised the abuse message (if not anonymous).
|name                |string         |Name of the submitter.
|text                |string         |Text of the abuse message.
|description         |string         |Description text of the album.
|status              |enum           |Status of the abuse report. Open or closed.
|actioner_id         |int            |ID of the user who dealt with the abuse report.
|result              |enum           |How the report was dealt with. Approved (actioned) or rejected (no action needed).
|created_at          |datetime       |Date the record was created.
|updated_at          |datetime       |Date of the last update to the record.  

