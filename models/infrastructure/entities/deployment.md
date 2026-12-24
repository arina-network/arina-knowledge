# entity `Deployment`

## description
A specific event or record of deploying a software build to a target environment.

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Deployment Type](/models/infrastructure/categories/deployment-type/), required
- [Deployment State](/models/infrastructure/categories/deployment-state/), required
- [Environment](/models/infrastructure/entities/environment.md), required
- Product, [projects.Product](/models/projects/entities/product.md), required
- Deployment Issue, [projects.Issue](/models/projects/entities/issue.md)
- [git.Branch](/models/git/entities/branch.md)
- Name, text, required
- Description, text
- Tags, list of [logic.Tag](/models/logic/entities/tag.md)
- Issues, list of [projects.Issue](/models/projects/entities/issue.md)
- Planned, datetime 
- Managed by, [Infrastructure Engineer](/models/infrastructure/actors/infrastructure-engineer.md)
- is Completed, boolean, required
- Started, datetime
- Finished, datetime
- Rollback, [Deployments](/models/projects/entities/deployment.md)
- Hotfixes, list of [Deployments](/models/projects/entities/deployment.md)
