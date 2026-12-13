# entity Product

## description
Solution designed to solve specific problems and deliver ongoing business value.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Product State](/models/projects/categories/product-state/)
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- is Active, boolean, required
- Launched, datetime
- Retired, datetime
- Owner, [Actor](/models/projects/entities/actor.md), required
- Managed by, [Actor](/models/projects/entities/actor.md)
