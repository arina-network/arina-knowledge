# table `TestItem`

## description
Storage for Entity structures.

## fields
- TestItemId, bigint, identity, primary key
- ContainerId, bigint, foreign key is [Test Item](/applications/quality/database/tables/test-item.md)
- TestItemTypeId, bigint, foreign key is [TestItemType](/applications/quality/database/tables/test-item-type.md), not null
- TestItemStateId, bigint, foreign key is [TestItemState](/applications/quality/database/tables/test-item-state.md), not null
- TestItemResultId, bigint, foreign key is [TestItemResult](/applications/quality/database/tables/test-item-result.md)
- ProjectId, bigint, foreign key is [Project](/applications/projects/database/tables/project.md)
- DeploymentId, bigint, foreign key is [Deployment](/applications/infrastructure/database/tables/deployment.md)
- TestSourceGitHubUrl, varchar, max length is 1000
- Code, varchar, max length is 20
- Name, varchar, max length is 200
- Description, varchar
- isTemplate, boolean
- OrderNo, int, not null
- ActualResult, varchar
- Estimate, varchar, max length is 100
- Planned, datetime, index 
- ManagedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- Started, datetime, index
- Finished, datetime, index
- AttemptNo, int
- TestSourceGitHubCommitSha, varchar, max length is 128
- SubmittedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- ResultIssueGitHubUrl, varchar, max length is 1000
- ResultIssueId, bigint, foreign key is [Issue](/applications/github/database/tables/issue.md)
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
