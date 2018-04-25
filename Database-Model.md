# Database Model

The database models in this page are described in MSON: https://apiblueprint.org/documentation/mson/tutorial.html.

## User

+ _id (ObjectID)
+ username (string)
+ email (string)
+ password (string)
+ api_token (string)
+ friends ([ObjectID])
+ followers ([ObjectID])
+ location 
  - longitude (number)
  - latitude (number)

## Status

+ _id (ObjectID)
+ userId (ObjectID)
+ status (string)
+ timeCreated (date)
+ location 
  - longitude (number)
  - latitude (number)