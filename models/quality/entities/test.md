# entity Test

## description
Execution of a Test Case.

## containers:
- [Test Run](/models/quality/entities/test-run.md)

## parts:
- [Test Result](/models/quality/entities/test-result.md)

## attributes:
- [Test Case](/models/quality/entities/test-case.md), required
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)
- Description, text
- Assigned To, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
