# Implemented Class Diagram
![Class Diagram](./images/Design.png)

# UI Diagram
![UI Diagram](./images/UI.png)

# Sequence Diagrams
![Sequence Diagrams](./images/seqdiag.png)

# Design Patterns

At this point in time our design is set to have the Orchestrator class function as the façade and hub for the logic of the program. I have reframed from filling out certain features in the Orchestrator, as I need do a round of development to ensure I implement them correctly. For example, right now to create a new task, you would call Orchestrator.getItemFactory.createTask(). 

However, I think a proper façade is supposed to have a function Orchestrator.newTask() that itself calls the Item factory. At this point in time, all of the class and function hierarchy to perform what we need is there, but masking it from the UI side isn't written down. I would prefer to not implement this ways, as It reduces organization of functions. I don't want our UI design linking a function to a button and looking at a list of searches, file managing, and factory options all under Orchestrator.


Several of the important tool classes, such as the factories and search engine have been marked as <<singleton>>, as I was unable to find a consistent way of a singleton's notation. This may be subject to change as it may be more prudent to simply have the orchestrator be a singleton, and it simple use 1 instance of each of those tool classes.

The 2 items which may need to be created at and given point, User and list-able items, have been given factories.

Finally, our biggest consideration was that both the Lists and the tasks had data associated with them and could not be a simple data structure. This is further complicated by Tasks being able to belong to multiple lists. We've solved this by giving the lists a hidden unique ID, and a give task will hold a list of IDs to which it belongs. Thus, if that task needs to be deleted completely, the IDs can be reference and each list can remove is, so we don't wind up with a null pointer exception.

