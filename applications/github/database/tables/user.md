# table `User`

## description
Storage for GitHub User.

## fields
- UserId, bigint, identity, primary key
- ActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- GitHubId, varchar, max length is 50, not null
- GitHubName, varchar, max length is 200
- GitHubUsername, varchar, max length is 100, not null
- Email, varchar, max length is 100, not null
- AvatarUrl, varchar, max length is 1000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
