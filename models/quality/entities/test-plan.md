# entity Test Plan

## description
A specific session where a selected group of Test Cases is executed.

## containers:
- [Project](/models/projects/entities/project.md)

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- [State](/models/quality/categories/state.md), required
- [Result](/models/quality/categories/result.md)
- Name, text, required
- Description, text
- [Deployment](/models/projects/entities/deployment.md)
- Manager, [Actor](/models/projects/entities/actor.md)
- Planned, datetime 
- Started, datetime
- Finished, datetime
