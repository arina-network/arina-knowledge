# entity Test Run

## description
A specific session where a selected group of Test Cases is executed.

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- Name, text, required
- Test Cases, list of [Test Case](/models/quality/entities/test-case.md)
- Assigned To, [Actor](/models/projects/entities/actor.md)
- is Open, boolean, required
- Started, datetime
- Finished, datetime
