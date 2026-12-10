# entity Test Suite

## description
Logical collection of related Test Cases grouped together to verify a specific testing goal.

## implements:
- [world.Space](/models/world/entities/space.md)

## parts:
- [Test Section](/models/quality/entities/test-section.md)
- [Test Case](/models/quality/entities/test-case.md)

## attributes:
- Name, text, required
- Description, text
- [Project](/models/projects/entities/project.md)
- [Product](/models/projects/entities/product.md)
- Manager, [Actor](/models/projects/entities/actor.md), required