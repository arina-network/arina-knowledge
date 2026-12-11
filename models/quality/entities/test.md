# entity Test

## description
Execution of a Test Case.

## containers:
- [Test Run](/models/quality/entities/test-run.md)

## parts:
- [Test Result](/models/quality/entities/test-result.md)

## attributes:
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)
- [Test Case](/models/quality/entities/test-case.md), required
- Managed by, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
- Actual Result, text
- Submitted by, [Actor](/models/projects/entities/actor.md), required
- Tags, list of [Tag](/models/quality/entities/tag.md)
