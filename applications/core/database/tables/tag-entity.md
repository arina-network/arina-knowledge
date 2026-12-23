# table `TagEntity`

## description
Many-to-many relation between Tag and Entity.

## attributes:
- TagId, bigint, foreign key is [Tag](/applications/core/database/tables/tag.md), primary key
- EntityId, bigint, foreign key is [Entity](/applications/core/database/tables/entity.md), primary key
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
