The is the Task object for the Triumph package. 

# Implementation
<br>You need to pass in a taskName and a C# Action and CancellationTokeSource or a TriumphAction.
When you run the task, it will call the method of the Action/TriumphAction. When you stop the task, it will call
The cancellation of the token source and return the task. You need to wait for the task to make sure the action
You passed in have been stopped. It is the caller’s job to response to the cancellation request of the source.

# Task Status
<br>
<br>NotStarted
<br>Running
<br>FinishedCancelled
<br>FinishedSucceed
<br>FinishedFailed


# Exception Process
<br>
When the action throw any exceptions, it will be caught by this object. The task will set the right status of the object and complete the task.