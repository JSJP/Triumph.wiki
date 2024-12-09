# Summary
TriumphEventQueue is the base class of the event Queue in Triumph project. To use this class, you need to have a sub-class inherit
from TriumphEventQueue and implement the callback method:

public virtual bool ProcessEvent(GenericEvent e)

Each event inserted into the queue will call this method and get processed. When return false will terminate the EventQueue task.

# Implementation

This is the Concurrent Queue that is used behind.
<br> protected BlockingCollection<GenericEvent> blockingQueue = new BlockingCollection<GenericEvent>();

When we call StartTriumphEventQueue method, the follow task will be started and run in a thread.
protected Task EventProcessorTask = null;

This method is also virtual and the sub-class can override it and change it's behavior. The default implementation is to check the 
status of the Queue and start a new task to run the event process. The task will keep monitoring the queue and process the event until
* The ProcessEvent method return false => FinishedSucceed
* You called the GetCancellationTokenSource of the EventQueue and called cancel on the source. => FinishedCancelled
* if you called StopTriumphEventQueue => FinishedCancelled
* Any exception happened in the ProcessEvent method. => FinishedFailed

# Start/Stop
* StartTriumphEventQueue to Start the running queue
* StopTriumphEventQueue/GetCancellationTokenSource=>token.Cancel to Stop the running queue
