# entity Test Run

## description
A specific session where a selected group of Test Cases is executed.

## containers:
- [Test Plan](/models/quality/entities/test-plan.md)

## parts:
- [Test](/models/quality/entities/test.md)

## attributes:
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
