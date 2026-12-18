# model Projects

## description
Planning, organizing, and guiding work of team.

## Actors
- [Project Manager](/models/projects/actors/project-manager.md) 

## Logical Data Structure

![Projects - Logical Data Structure](/models/projects/diagrams/projects-lds.svg)

### categories:
- [Priority](/models/projects/categories/priority/)
- [Project State](/models/projects/categories/project-state/)
- [Issue Type](/models/projects/categories/issue-type/)
- [Issue State](/models/projects/categories/issue-state/)
- [Work Type](/models/projects/categories/work-type/)
- [Product State](/models/projects/categories/product-state/)
- [Milestone State](/models/projects/categories/milestone-state/)
- [Deployment Type](/models/projects/categories/deployment-type/)
- [Deployment State](/models/projects/categories/deployment-state/)

### entities:

- [Actor](/models/projects/entities/actor.md)
- [Actor Type](/models/projects/entities/actor-type.md)
- [Actor Access](/models/projects/entities/actor-access.md)
- [Role](/models/projects/entities/role.md)
- [Project](/models/projects/entities/project.md)
- [Issue](/models/projects/entities/issue.md)
- [Issue Comment](/models/projects/entities/issue-comment.md)
- [Work](/models/projects/entities/work.md)
- [Product](/models/projects/entities/product.md)
- [Milestone](/models/projects/entities/milestone.md)
- [Deployment](/models/projects/entities/deployment.md)
- [Tag](/models/projects/entities/tag.md)

## Business Process Model

### Manage Actors
- create Actor
- modify Actor
- grant Actor Access
- revoke Actor Access

### Manage Projects
- create Project
- modify Project
- create Issue
- modify Issue
- submit Work
- create Product
- modify Product
- create Milestone
- modify Milestone

### Manage Deployments
- create Deployment
- modify Deployment
- start Deployment
- finish Deployment
