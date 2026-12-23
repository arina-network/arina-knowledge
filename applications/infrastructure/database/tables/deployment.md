# table `Deployment`

## description
Storage for Deployment.

## fields
- DeploymentId, bigint, identity, primary key
- DeploymentTypeId, bigint, foreign key is [DeploymentType](/applications/infrastructure/database/tables/deployment-type.md)
- DeploymentStateId, bigint, foreign key is [DeploymentState](/applications/infrastructure/database/tables/deployment-state.md)
- DeploymentIssueGitHubUrl, varchar, max length is 1000
- DeploymentIssueId, bigint, foreign key is [Issue](/applications/github/database/tables/issue.md)
- ProductId, bigint, foreign key is [Product](/applications/projects/database/tables/product.md)
- BranchId, bigint, foreign key is [Branch](/applications/github/database/tables/branch.md)
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- Planned, datetime 
- ManagedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- isCompleted, boolean, not null
- Started, datetime
- Finished, datetime
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
