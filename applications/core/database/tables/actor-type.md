# table `ActorType`

## description
Storage for Actor Type.

## fields
- ActorTypeId, bigint, identity, primary key
- GitHubUrl, varchar, max length is 500
- Name, varchar, max length is 100, not null
- Description, varchar, max length is 1000
- isUser, boolean
- isLegalPerson, boolean
- isGroup, boolean
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
