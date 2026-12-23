# table `Entity`

## description
Storage for Entity.

## fields
- EntityId, bigint, identity, primary key
- GitHubUrl, varchar, max length is 1000
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
