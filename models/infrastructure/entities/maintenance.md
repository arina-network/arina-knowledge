# entity Maintenance

## description
Represents an instance of performing scheduled or unscheduled upkeep, updates, or repairs on a target environment.

## attributes:
- [Maintenance Type](/models/infrastructure/categories/maintenance-type/), required
- [Maintenance State](/models/infrastructure/categories/maintenance-state/), required
- [Environment](/models/infrastructure/entities/environment.md), required
- Name, text, required
- Description, text
- Issues, list of [Issue](/models/projects/entities/issue.md)
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Planned, datetime 
- Managed by, [Infrastructure Engineer](/models/infrastructure/actors/infrastructure-engineer.md)
- is Completed, boolean, required
- Started, datetime
- Finished, datetime
- Rollback, [Maintenance](/models/infrastructure/entities/maintenance.md)
