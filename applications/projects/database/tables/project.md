# table `Project`

## description
Storage for Project.

## fields
- ProjectId, bigint, identity, primary key
- GitHubUrl, varchar, max length is 1000
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- ManagedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- isClosed, boolean, not null
- Started, datetime
- Finished, datetime
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
