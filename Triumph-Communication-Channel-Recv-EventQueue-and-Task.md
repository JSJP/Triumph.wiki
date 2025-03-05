Class: CommunicationChannelRecvQueue

This is the Recv Task for a channel. It need a channel object and it will start an Event Queue and Task behind. 

The Event Queue is actually dummy and won't process any event. The Task is actually hang in the Recv operation of the Channel Implementation.

Events it emits
1.  CommunicationChannelEventRecvData, Once it reads a data from the channel implementation.
2.  CommunicationChannelEventRecvError, once it gets a null from the recv operation on the channel implementation.
3.  CommunicationChannelEventRecvError, if any exception happends in the Recv operation.

Start Recv Queue: StartCommunicationChannelRecvQueue
1. It will start the Event Queue
2. It will start the Recv Task using the RecvBufferByImp method from Channel input.

Stop Recv Queue: StopCommunicationChannelRecvQueue
1. It will stop the Event Queue first.
2. Call the cancellation token of the Recv Task and then wait for the end of the Recv TriumphTask
