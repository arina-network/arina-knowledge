# entity Milestone

## description
Significant event, checkpoint, or turning point that marks important progress or the completion of a key stage. 

## containers:
- [Project](/models/projects/entities/project.md)

## attributes:
- [Milestone State](/models/projects/categories/milestone-state/)
- Name, text, required
- Description, text
- Tags, list of [Tag](/models/projects/entities/tag.md)
- is Closed, boolean, required
- Started, datetime
- Finished, datetime
- Manager, [Actor](/models/projects/entities/actor.md)
