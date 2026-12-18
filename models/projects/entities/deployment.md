# entity Deployment

## description
Installing, configuring, and activating a software build in a target environment.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Deployment Type](/models/projects/categories/deployment-type/), required
- [Deployment State](/models/projects/categories/deployment-state/), required
- [Product](/models/projects/entities/product.md), required
- [Milestone](/models/projects/entities/milestone.md)
- [git.Branch](/models/git/entities/branch.md)
- Name, text, required
- Description, text
- Issues, list of [Issue](/models/projects/entities/issue.md)
- Tags, list of [Tag](/models/projects/entities/tag.md)
- Planned, datetime 
- Managed by, [Actor](/models/projects/entities/actor.md)
- is Completed, boolean, required
- Started, datetime
- Finished, datetime
- Rollback, [Deployments](/models/projects/entities/deployment.md)
- Hotfixes, list of [Deployments](/models/projects/entities/deployment.md)
