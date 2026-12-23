# table `ActorTag`

## description
Many-to-many relation between Actor and Tag.

## attributes:
- ActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), primary key
- TagId, bigint, foreign key is [Tag](/applications/core/database/tables/tag.md), primary key
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
