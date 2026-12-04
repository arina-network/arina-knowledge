# entity Issue

## containers:
- [Project](/models/projects/entities/project.md)
- [Issue](/models/projects/entities/issue.md)

## Parts:
- [Issue](/models/projects/entities/issue.md)

## Attributes:
- Name, text, required
- Type, [Issue Type](/models/projects/categories/issue-type.md)
- Priority, [Issue Priority](/models/projects/categories/issue-priority.md)
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Source, text
- is Open, boolean, required
- Started, datetime
- Finished, datetime
- Contributors, list of [Actor](/models/projects/entities/actor.md)
