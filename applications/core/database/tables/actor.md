# table `Actor`

## description
Storage for Actor entities.

## fields
- ActorId, bigint, identity, primary key
- Key, uuid, index
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- Email, varchar, max length is 100, not null
- isActive, boolean
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
