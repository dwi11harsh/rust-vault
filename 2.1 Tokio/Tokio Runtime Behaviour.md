
> **Basic Overview**
> At its most basic level, a runtime has a collection of tasks that need to be scheduled.
> 
> It will repeatedly remove a task from that collection and schedule it (by calling poll).
> 
> When the collection is empty, the thread will go to sleep until a task is added to the collection.

