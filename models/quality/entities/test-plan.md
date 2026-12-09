# entity Test Plan

## description
A specific session where a selected group of Test Cases is executed.

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- Name, text, required
- [Milestone](/models/projects/entities/milestone.md)
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)
- Description, text
- Manager, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
