# table `Product`

## description
Storage for Product.

## fields
- ProductId, bigint, identity, primary key
- GitHubUrl, varchar, max length is 1000
- Name, varchar, max length is 200, not null
- Description, varchar, max length is 2000
- ManagedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md)
- isActive, boolean, not null
- Launched, datetime
- Retired, datetime
- CreatedTime, datetime, not null
- CreatedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
- ModifiedTime, datetime, not null
- ModifiedByActorId, bigint, foreign key is [Actor](/applications/core/database/tables/actor.md), not null
