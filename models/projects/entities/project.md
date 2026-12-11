# entity Project

## description
Set of tasks that must be completed within a defined timeline to accomplish a specific set of goals.

## containers:
- [Project](/models/projects/entities/project.md)

## parts:
- [Project](/models/projects/entities/project.md)
- [Issue](/models/projects/entities/issue.md)
- [Product](/models/projects/entities/product.md)
- [Milestone](/models/projects/entities/milestone.md)
- [Deployment](/models/projects/entities/deployment.md)

## attributes:
- [Project State](/models/projects/entities/project-state.md)
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Started, datetime
- Finished, datetime
- Owner, [Actor](/models/projects/entities/actor.md), required
- Manager, [Actor](/models/projects/entities/actor.md)
