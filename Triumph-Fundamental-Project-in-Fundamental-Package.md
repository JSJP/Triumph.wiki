This project has all the fundamental functions and frameworks for all the further development.

# Communication
## Concepts
### CommunicationClient
Communication Client is the common concept of a "Client". That is the overall of a client connect to a 
server. The client could use whatever protocol like TCP/UDP/Http/NamedPipes to connect to server. To create
a client, we need 3 information:
* clientName: Name of the client
* address: Address of the server
* connectionManager: the interface that will handle the connection connected.
<br> public CommunicationClient(string clientName, String address, CommunicationConnectionManager connectionManager)

<br> Because we always use async method to connect to the server. The connect result is actually same as accept result
in server. So we use the CommunicationConnectionManager to handle the connections for both client/server. 

#### Base Class: TriumphEventQueue
This is a Event Queue class, it will have a Event Queue. The following events process in the base class of CommunicationClient
* CommunicationClientConnectingEvent
* CommunicationClientConnectFailedEvent
* CommunicationIncomingConnectionEvent
* CommunicationDisconnectConnectionEvent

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
* StopServerTask, it will stop the event queue itself and stop the connection manager.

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
