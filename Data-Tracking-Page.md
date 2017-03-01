# Data Tracking

Using this to keep track of how far data models are progressing.

|Model          |Wiki doc|DB fields|Eloquent model|Relationships|
|---------------|--------|---------|--------------|-------------|
|AbuseReport    |        |         |              |             |
|Album          |        |         |              |             |
|Ban            |        |         |              |             |
|Image          |        |         |              |             |
|Message        |        |         |              |             |
|Session        |        |         |              |             |
|TransactionLog |        |         |              |             |
|User           |x       |x        |x             |             |

# Relationships
## AbuseReport
* handling_user() : belongsTo('User')
* reporting_user() : belongsTo('User')
* images() : belongsToMany('Image')
* bans() : belongsToMany('Ban')

## Album
* user() : belongsTo('User')
* images() : hasMany('Image')

## Ban
* creator_user() : belongsTo('User')
* banned_user() : belongsTo('User')

## Image
* album() : belongsTo('Album')
* uploader() : belongsTo('User')

## Message
* creator_user() : belongsTo('User')

## Session
* user() : belongsTo('User')

## TransactionLog
* user() : belongsTo('User')

## User
* abuse_reports() : hasMany('AbuseReport')
* albums() : hasMany('Album')
* bans() : hasMany('Ban')
* images() : hasMany('Image')
* messages() : hasMany('Message')
* sessions() : hasMany('Session')
* transactions() : hasMany('TransactionLog')
