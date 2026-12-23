# table `Tag`

## description
Storage for Tag entities.

## fields:
- TagId, bigint, identity, primary key
- Name, varchar, max length is 100, not null
- Description, varchar, max length is 1000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
