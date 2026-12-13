# entity Test Step

## description
Single, specific action performed in sequence during a Test Case.

## containers:
- [Test Case](/models/quality/entities/test-case.md)

## attributes:
- Order No, integer, required
- Code, text
- Name, text
- Description, text, required
- Expected Result, text 
- Estimate, text
- is Shared, boolean
- Tags, list of [Tag](/models/quality/entities/tag.md)
