# model Infrastructure

## description
Encompasses the foundational hardware, cloud services, networking, storage, and runtime environments required to deploy, run, and scale applications reliably.

## Actors
- [Infrastructure Engineer](/models/infrastructure/actors/Infrastructure-engineer.md)

## Logical Data Structure

![Infrastructure - Logical Data Structure](/models/infrastructure/diagrams/infrastructure-lds.svg)

### Categories
- [Cloud Type](/models/infrastructure/categories/cloud-type/)
- [Environment Type](/models/infrastructure/categories/environment-type/)
- [Deployment Type](/models/infrastructure/categories/deployment-type/)
- [Deployment State](/models/infrastructure/categories/deployment-state/)
- [Maintenance Type](/models/infrastructure/categories/maintenance-type/)
- [Maintenance State](/models/infrastructure/categories/maintenance-state/)

### Entities
- [Cloud](/models/infrastructure/entities/cloud.md)
- [Environment](/models/infrastructure/entities/environment.md)
- [Deployment](/models/infrastructure/entities/deployment.md)
- [Maintenance](/models/infrastructure/entities/maintenance.md)
- [Database](/models/infrastructure/entities/database.md)
- [Cluster](/models/infrastructure/entities/cluster.md)
- [Node Pool](/models/infrastructure/entities/node-pool.md)
- [Node](/models/infrastructure/entities/node.md)

## Business Process Model

### Manage Deployments
- create Deployment
- modify Deployment
- start Deployment
- finish Deployment

### Manage Maintenances
- create Maintenance
- modify Maintenance
- start Maintenance
- finish Maintenance
