# entity Deployment

## description
Installing, configuring, and activating a software build in a target environment.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Deployment State](/models/projects/entities/deployment-state.md), required
- [Product](/models/projects/entities/product.md), required
- [Milestone](/models/projects/entities/milestone.md)
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Planned, datetime 
- Started, datetime
- Finished, datetime
- Manager, [Actor](/models/projects/entities/actor.md)
