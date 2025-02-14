The is the Task object for the Triumph package. 

# Implementation
<br>You need to pass in a taskName and a C# Action and CancellationTokeSource or a TriumphAction.
When you run the task, it will call the method of the Action/TriumphAction. When you stop the task, it will call
The cancellation of the token source and return the task. You need to wait for the task to make sure the action
You passed in have been stopped. It is the caller’s job to response to the cancellation request of the source.

# Task Status
<br>
![image](https://github.com/user-attachments/assets/54870b70-700a-4b5d-9a90-a1eb15d8cc9e)

# Exception Process
<br>
When the action throw any exceptions, it will be caught by this object. The task will set the right status of the object and complete the task.