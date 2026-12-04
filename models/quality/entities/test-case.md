# entity Test Case

## description
Check whether a specific feature or behavior of a system works as intended.

## containers:
- [Test Suite](/models/quality/entities/test-suite.md)
- [Test Section](/models/quality/entities/test-section.md)
- [Test Case](/models/quality/entities/test-case.md)

## parts:
- [Test Case](/models/quality/entities/test-case.md)
- [Test Step](/models/quality/entities/test-step.md)

## attributes:
- Name, text, required
- [State](/models/quality/categories/state.md), required
- [Priority](/models/quality/categories/priority.md)
- Description, text
- Preconditions, text
- is Automated, boolean
- Estimate, text
- Managed by, [Actor](/models/projects/entities/actor.md)