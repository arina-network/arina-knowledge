# entity Test Run

## description
A specific session where a selected group of Test Cases is executed.

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- Name, text, required
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)
- Test Cases, list of [Test Case](/models/quality/entities/test-case.md)
- Description, text
- Assigned To, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
