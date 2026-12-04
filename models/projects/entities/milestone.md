# entity Milestone

## description
Significant event, checkpoint, or turning point that marks important progress or the completion of a key stage. 

## containers:
- [Milestone](/models/projects/entities/milestone.md)

## parts:
- [Milestone](/models/projects/entities/milestone.md)

## attributes:
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- is Open, boolean, required
- Started, datetime
- Finished, datetime
- Owner, [Actor](/models/projects/entities/actor.md), required
- Manager, [Actor](/models/projects/entities/actor.md)
