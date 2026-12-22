# entity Actor Access

## description
Grants an actor a specific role, optionally scoped to a space or entity, determining which processes the actor can perform.

## containers:
- [Actor](/models/projects/entities/actor.md)

## attributes:
- [Role](/models/projects/entities/role.md), required
- [world.Space](/models/world/entities/space.md)
- [logic.Entity](/models/logic/entities/entity.md)
- Description, text
- Tags, list of [Tag](/models/logic/entities/tag.md)
- From, datetime
- To, datetime
