# table `DeploymentState`

## fields
- DeploymentStateId, bigint, identity, primary key
- GitHubUrl, varchar, max length is 1000
- Name, nvarchar, max length is 100, not null
- Description, nvarchar, max length is 1000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, not null, foreign key is [Actor](/applications/core/database/tables/actor.md)
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, not null, foreign key is [Actor](/applications/core/database/tables/actor.md)
