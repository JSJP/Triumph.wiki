This project has all the fundamental functions and frameworks for all the further development.

# Communication
## Concepts
### CommunicationClient
Communication Client is the common concept of a "Client". That is the overall of a client connect to a 
server. The client could use whatever protocol like TCP/UDP/Http/NamedPipes to connect to server. To create
a client, we need 3 information:
* ClientName: Name of the client
* ServerAddress: Address of the server
* connectionManager: the interface that will handle the connection connected.
<br> public CommunicationClient(string clientName, String address, CommunicationConnectionManager connectionManager)

<br> Because we always use async method to connect to the server. The connect result is actually same as accept result
in server. So we use the CommunicationConnectionManager to handle the connections for both client/server. 

#### Base Class: TriumphEventQueue
This is a Event Queue class, it will have a Event Queue. The following events process in the base class of CommunicationClient
* CommunicationClientConnectionStatusUpdate
<blockquote>&nbsp;&nbsp;&nbsp;&nbsp;ChannelImpNull-UnitTest ClientConnectFailedTest_ImpNull</blockquote>
<blockquote>&nbsp;&nbsp;&nbsp;&nbsp;InitFailed-UnitTest ClientConnectFailedTest_InitFailed</blockquote>
<blockquote>&nbsp;&nbsp;&nbsp;&nbsp;Connecting-this is just a status update. Don't need unittest</blockquote>
<blockquote>&nbsp;&nbsp;&nbsp;&nbsp;ConnectTimeout-UnitTest ClientConnectFailedTest_ConnectTimeout</blockquote>
<blockquote>&nbsp;&nbsp;&nbsp;&nbsp;ConnectFailed-UnitTest ClientConnectFailedTest_ConnectAsyncFailed</blockquote>

* CommunicationDisconnectConnectionEvent
* CommunicationClientConnectingEvent
* CommunicationClientConnectFailedEvent
* CommunicationIncomingConnectionEvent

#### Threads
This class will have at least 2 tasks after start.
* EventQueue Task
* ConnectionManager Task(depends on the running mode of connection manager)

#### Start/Stop
* StartCommunicationClient, this will start the event queue of itself and call StartClient of connectionManager.
* StopCommunicationClient, it will stop the event queue itself and stop the connection manager.

### CommunicationServer
This is the server object. 

#### Base Class: TriumphEventQueue
This is a Event Queue class, it will have a Event Queue. The following events process in the base class of CommunicationServer
* CommunicationConnectionManagerAcceptFailedEvent
<br> when the server accept failed. This Event Queue will return false to stop the event queue task. The Event Queue Task is actually 
returned when Start Server Task. That means, the app which monitors the CommunicationServer Task will be notified.

#### Threads
This class will have at least 2 tasks after start.
* EventQueue Task, this is to handle the event from connection manager.
* ConnectionManager Task(depends on the running mode of connection manager)

#### Start/Stop
* StartServerTask, this will start the event queue of itself and call StartServer of connectionManager.
* StopServerTask, it will stop the event queue itself and stop the Connection Manager.

### CommunicationConnectionManager
This is the shared component between the client/server. This class is the base class for the connection manager.
When Client have a success connect or Server has a success accept, it will pass the handle to the connection manager.
The connection manager will use the CommunicationConnectionFactory instance passed in the constructor method to generate
the whole communication framework.

#### Base Class: TriumphEventQueue
This is a Event Queue class, it will have a Event Queue. The following events process in the base class of CommunicationServer

* CommunicationIncomingConnectionEvent
<br> When a connection is established, this event will notify the connection manager to setup the communication framework.
The subclass override this method 
<br> public virtual CommunicationConnection IncomingConnection(CommunicationConnection connection)
<br> to change the behavior of the event;

* CommunicationDisconnectConnectionEvent
<br> When a connection is disconnected, this event will be notified to the connection manager.
<br> Override this method to do some extra work
<br> public virtual bool DisconnectConnection(CommunicationConnection connection)

#### Threads
This class will have at least 2 tasks after start.
* EventQueue Task, this is to handle the event from connection manager.
* ConnectionManager Task(depends on the running mode of connection manager)

#### Start/Stop
* StartServer/StartClient, to start the Connection Manager for Server/Client. For Server, the task will listen to
the address. For Client, it will use as target address to connect.
* StopConnectionManager, it will stop the event queue itself and stop the connection manager.
When Stop the connection manager, it will also stop all the connections managed by the connection manager.

# CSV
# DataStructure
# Encrypt
# Event
# Log
# Math
# NativeLibrary
# Network
# Object
# PlaceHolderUtility
# PremitiveDataTypes
# ProcessUility
# Serialization
# TaskUtility
# UnitTest
# AppParameters
# InitConfig
# WindowsUtility
