# table `TestItem`

## description
Storage for Entity structures.

## fields
- TestItemId, bigint, identity, primary key
- ContainerId, bigint, foreign key is [Test Item](/applications/quality/database/tables/test-item.md)
- TestItemTypeId, bigint, foreign key is [TestItemType](/applications/quality/database/tables/test-item-type.md), index, not null
- TestItemStateId, bigint, foreign key is [TestItemState](/applications/quality/database/tables/test-item-state.md), index, not null
- TestItemResultId, bigint, foreign key is [TestItemResult](/applications/quality/database/tables/test-item-result.md), index
- ProjectId, bigint, foreign key is [Deployment](/applications/projects/database/tables/project.md)
- DeploymentId, bigint, foreign key is [Deployment](/applications/infrastructure/database/tables/deployment.md)
- TestSourceGitHubUrl, varchar, max length is 1000
- Code, varchar, max length is 20
- Name, varchar, max length is 200, not null
- Description, varchar
- isTemplate, boolean
- OrderNo, int, not null
- ActualResult, varchar
- Estimate, varchar, max length is 100
- Planned, datetime 
- ManagedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- Started, datetime
- Finished, datetime
- SubmittedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
