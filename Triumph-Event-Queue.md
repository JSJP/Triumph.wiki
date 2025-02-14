Triumph Event Queue is the base class for all Event Queue class. 

![image](https://github.com/user-attachments/assets/eb0d438e-5ec6-4c82-bd2a-aeba44e9086c)

This is the procedure of StartTriumphEventQueue
![image](https://github.com/user-attachments/assets/6056bc13-6d87-4570-a6ad-c9b872231a0e)

The Action which will run in the Task will add a Task Start Event to queue first and then after the message process loop starts, it will 
popup the event and process. It will then send the Task Started Signal to the caller thread. 

Potential Issue here:
If the Action somehow goes wrong, the event actually didn't start the event queue processor. Then the Caller could possible hang there forever.
The solution here is the create a privileged event TriumphEventQueueControlEvent, which will first be processed by the TriumphEventQueue.
The event will be processed and the caller will be notified for sure no matter how is the ProcessEvent implemented.