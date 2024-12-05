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

#### Base Class: TriumphEventQueue
This is a Event Queue class, it will have a Event Queue. The following events process in the base class of CommunicationClient
##### CommunicationClientConnectingEvent
##### CommunicationClientConnectFailedEvent
##### CommunicationIncomingConnectionEvent
##### CommunicationDisconnectConnectionEvent

#### Start/Stop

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
