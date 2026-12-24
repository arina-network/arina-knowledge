# entity `Environment`

## description
Represents a specific collection of infrastructure resources, configurations, and network settings designated for running software.

## parts:
- [Database](/models/infrastructure/entities/database.md)
- [Cluster](/models/infrastructure/entities/cluster.md)
- [Storage](/models/infrastructure/entities/storage.md)

## attributes:
- [Environment Type](/models/infrastructure/categories/environment-type/), required
- [Cloud](/models/infrastructure/entities/cloud.md)
- Name, text, required
- Description, text
- Managed by, [Infrastructure Engineer](/models/infrastructure/actors/infrastructure-engineer.md)
