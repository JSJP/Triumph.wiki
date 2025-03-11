Class: CommunicationServer

Base Class: TriumphEventQueue

Constructor:
* serverName: Name of the server
* address: the address of the server for identify.
* connectionManager: The connection manager used to handle the accept operation/manage all the incoming connections.

The server class for all different kind of servers. It could be http/tcp/udp/message queue server. 

Input Events:
* CommunicationConnectionManagerAcceptFailedEvent: When the connection accept failed.
* CommunicationConnectionManagerQueueStopEvent: The message queue of the connection manage stopped.

**TODO: We should also report the incoming connection/disconnection from the connection manager to server.**

Start Server
* Method:StartCommunicationServer

It will start the Event Queue Task first. Then, it will call the StartServer method of the connection manager. 

Stop Server
The server could stop by itself for error or instruction of connection. Or the App can initialize a stop operation when ever it needs. 

When the following events happen.
*CommunicationConnectionManagerAcceptFailedEvent
*CommunicationConnectionManagerQueueStopEvent

**TODO: Add the connection requested close event here**

When the App initialize a stop operation, it will call the method: StopCommunicationServer. it will stop the EventQueue and connection manager.
