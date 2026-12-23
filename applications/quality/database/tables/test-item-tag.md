# table `TestItemTag`

## description
Many-to-many relation between TestItem and Tag.

## attributes:
- TestItemId, bigint, foreign key is [TestItem](/applications/quality/database/tables/test-item.md),  primary key
- TagId, bigint, foreign key is [Tag](/applications/core/database/tables/tag.md), primary key
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
