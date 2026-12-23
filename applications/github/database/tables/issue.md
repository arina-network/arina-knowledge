# table `Issue`

## description
Storage for GitHub Issue.

## fields
- IssueId, bigint, identity, primary key
- IssueTypeId, bigint, foreign key is [IssueType](/applications/github/database/tables/issue-type.md)
- IssueStateId, bigint, foreign key is [IssueState](/applications/github/database/tables/issue-state.md)
- RepositoryId, bigint, foreign key is [Repository](/applications/github/database/tables/repository.md), not null
- GitHubId, bigint, identity, primary key
- GitHubNumber, int, identity, primary key
- GitHubUrl, varchar, max length is 1000
- GitHubIssueType, varchar, max length is 100
- GitHubIssueState, varchar, max length is 100
- GitHubMilestone, varchar, max length is 100
- GitHubAssignees, varchar, max length is 1000
- GitHubLabels, varchar, max length is 1000
- Name, varchar, max length is 1000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- isClosed, boolean
- ClosedTime, datetime, not null
- ClosedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
