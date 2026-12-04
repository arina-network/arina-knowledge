# entity Project

## description
Set of tasks that must be completed within a defined timeline to accomplish a specific set of goals.

## containers:
- [Project](/models/projects/entities/project.md)

## parts:
- [Project](/models/projects/entities/project.md)
- [Task](/models/projects/entities/task.md)

## attributes:
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- is Open, boolean, required
- Started, datetime
- Finished, datetime
- Owner, [Actor](/models/projects/entities/actor.md), required
- Manager, [Actor](/models/projects/entities/actor.md)
