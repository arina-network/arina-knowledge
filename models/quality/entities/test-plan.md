# entity Test 

## description
A specific session where a selected group of Test Cases is executed.

## parts:
- [Test Run](/models/quality/entities/test-run.md)

## attributes:
- Name, text, required
- Description, text
- [Milestone](/models/projects/entities/milestone.md)
- is Open, boolean, required
- Started, datetime
- Finished, datetime
- Manager, [Actor](/models/projects/entities/actor.md)
