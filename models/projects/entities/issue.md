# entity Issue

## containers:
- [Project](/models/projects/entities/project.md)
- [Issue](/models/projects/entities/issue.md)

## Parts:
- [Issue](/models/projects/entities/issue.md)
- [Issue Comment](/models/projects/entities/issue-comment.md)
- [Work](/models/projects/entities/work.md)

## Attributes:
- [Issue Type](/models/projects/categories/issue-type/), required
- [Issue State](/models/projects/categories/issue-state/), required
- [Priority](/models/projects/categories/priority/)
- [Milestone](/models/projects/entities/milestone.md)
- [Product](/models/projects/entities/product.md)
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/logic/entities/tag.md)
- is Closed, boolean, required
- Started, datetime
- Finished, datetime
- Assignees, list of [Actor](/models/projects/entities/actor.md)
