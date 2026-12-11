# entity Deployment

## description
Installing, configuring, and activating a software build in a target environment.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Deployment Type](/models/projects/entities/deployment-type.md), required
- [Deployment State](/models/projects/entities/deployment-state.md), required
- [Deployment Result](/models/projects/entities/deployment-result.md)
- [Product](/models/projects/entities/product.md), required
- [Milestone](/models/projects/entities/milestone.md)
- Name, text, required
- Description, text
- Issues, list of [Issue](/models/projects/entities/issue.md)
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Planned, datetime 
- Managed by, [Actor](/models/projects/entities/actor.md)
- Started, datetime
- Finished, datetime
- Hotfixes, list of [Deployments](/models/projects/entities/deployment.md)
