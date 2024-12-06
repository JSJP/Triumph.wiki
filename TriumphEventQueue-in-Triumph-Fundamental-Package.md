# Summary
TriumphEventQueue is the base class of the event Queue in Triumph project. To use this class, you need to have a sub-class inherit
from TriumphEventQueue and implement the callback method:

public virtual bool ProcessEvent(GenericEvent e)

Each event inserted into the queue will call this method and get processed. When return false will terminate the EventQueue task.

# Implementation

This is the Concurrent Queue that is used behind.
        /// <summary>
        /// The concurrent queue to store the event;
        /// </summary>
        protected BlockingCollection<GenericEvent> blockingQueue = new BlockingCollection<GenericEvent>();

