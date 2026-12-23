# table `Structure`

## description
Storage for GitHub Structure.

## fields
- StructureId, bigint, identity, primary key
- ContainerId, bigint, foreign key is [Container](/applications/github/database/tables/structure.md)
- EntityId, bigint, foreign key is [Actor](/applications/core/database/tables/entity.md), not null
- RepositoryId, bigint, foreign key is [Repository](/applications/github/database/tables/repository.md), not null
- GitHubUrl, varchar, max length is 1000
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
