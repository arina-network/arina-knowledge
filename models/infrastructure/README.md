# model Infrastructure

## description
Encompasses the foundational hardware, cloud services, networking, storage, and runtime environments required to deploy, run, and scale applications reliably.

## Actors
- [Infrastructure Engineer](/models/infrastructure/actors/infrastructure-engineer.md)

## Logical Data Structure

![Infrastructure - Logical Data Structure](/models/infrastructure/diagrams/infrastructure-lds.svg)

### Categories
- [Cloud Type](/models/infrastructure/categories/cloud-type/)
- [Environment Type](/models/infrastructure/categories/environment-type/)
- [Database Type](/models/infrastructure/categories/database-type/)
- [Workload Type](/models/infrastructure/categories/workload-type/)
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
- [Server](/models/infrastructure/entities/server.md)
- [Cluster](/models/infrastructure/entities/cluster.md)
- [Node Pool](/models/infrastructure/entities/node-pool.md)
- [Node](/models/infrastructure/entities/node.md)
- [Workload](/models/infrastructure/entities/workload.md)
- [Storage](/models/infrastructure/entities/storage.md)
- [Bucket](/models/infrastructure/entities/bucket.md)

## Business Process Model

### Manage
- create Deployment
- modify Deployment
- cancel Deployment
- postpone Deployment
- create Maintenance
- modify Maintenance
- cancel Maintenance
- postpone Maintenance

### Execute
- start Deployment
- finish Deployment
- start Maintenance
- finish Maintenance
