# entity Product

## description
Solution designed to solve specific problems and deliver ongoing business value.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Owner, [Actor](/models/projects/entities/actor.md), required
- Manager, [Actor](/models/projects/entities/actor.md)
