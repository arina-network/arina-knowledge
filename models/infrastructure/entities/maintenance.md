# entity `Maintenance`

## description
Represents an instance of performing scheduled or unscheduled upkeep, updates, or repairs on a target environment.

## attributes:
- [Maintenance Type](/models/infrastructure/categories/maintenance-type/), required
- [Maintenance State](/models/infrastructure/categories/maintenance-state/), required
- [Environment](/models/infrastructure/entities/environment.md), required
- Maintenance Issue, [projects.Issue](/models/projects/entities/issue.md)
- Name, text, required
- Description, text
- Tags, list of [logic.Tag](/models/logic/entities/tag.md)
- Issues, list of [projects.Issue](/models/projects/entities/issue.md)
- Planned, datetime 
- Managed by, [Infrastructure Engineer](/models/infrastructure/actors/infrastructure-engineer.md)
- is Completed, boolean, required
- Started, datetime
- Finished, datetime
- Rollback, [Maintenance](/models/infrastructure/entities/maintenance.md)
