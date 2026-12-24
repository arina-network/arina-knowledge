# entity Test Plan

## description
A specific session where a selected group of Test Cases is executed.

## containers:
- [Project](/models/projects/entities/project.md)

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- [Deployment](/models/infrastructure/entities/deployment.md)
- [State](/models/quality/categories/state.md), required
- [Result](/models/quality/categories/result.md)
- Name, text, required
- Description, text
- is Template, boolean
- Tags, list of [Tag](/models/quality/entities/tag.md)
- Planned, datetime 
- Managed by, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
