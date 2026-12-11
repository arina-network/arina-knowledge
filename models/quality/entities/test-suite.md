# entity Test Suite

## description
Logical collection of related Test Cases grouped together to verify a specific testing goal.

## parts:
- [Test Section](/models/quality/entities/test-section.md)
- [Test Case](/models/quality/entities/test-case.md)

## attributes:
- [Project](/models/projects/entities/project.md)
- [Product](/models/projects/entities/product.md)
- Order No, integer, required
- Code, text
- Name, text, required
- Description, text
- Estimate, text
- Tags, list of [Tag](/models/quality/entities/tag.md)
