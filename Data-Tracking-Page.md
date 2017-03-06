# Data Tracking

Using this to keep track of how far data models are progressing.

|Model          |Wiki doc|DB fields|Eloquent model|Tests|Relationships|Policy
|---------------|--------|---------|--------------|-----|-------------|------
|AbuseReport    |        |         |              |     |             |
|Album          |        |         |              |     |             |
|Ban            |        |         |              |     |             |
|Image          |        |         |              |     |             |
|Message        |        |         |              |     |             |
|Session        |        |         |              |     |             |
|TransactionLog |        |         |              |     |             |
|User           |x       |x        |x             |     |             |

# Relationships
## AbuseReport
* actioner() : belongsTo('User')
* reporter() : belongsTo('User')
* images() : belongsToMany('Image')
* bans() : belongsToMany('Ban')

## Album
* creator() : belongsTo('User')
* images() : hasMany('Image')

## Ban
* creator() : belongsTo('User')
* recipient() : belongsTo('User')

## Image
* album() : belongsTo('Album')
* creator() : belongsTo('User')

## Message
* creator() : belongsTo('User')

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
