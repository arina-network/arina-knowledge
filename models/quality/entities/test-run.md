# entity Test Run

## description
A specific session where a selected group of Test Cases is executed.

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)
- Name, text, required
- Description, text
- Test Cases, list of [Test Case](/models/quality/entities/test-case.md)
- Assigned To, [Actor](/models/projects/entities/actor.md)
- Planned, datetime 
- Started, datetime
- Finished, datetime
