# Common
On the Client side the "ConnectionContainer" is optional. But on the server side the "ServerConnectionContainer" is required to listen and communicate with the clients. The advantages of the ServerConnectionContainer are:
* Is able to create a TCP listener
* Is able to create a UDP listener
* Is able to create a Bluetooth listener
* Is able to allow/deny UDP/Bluetooth connection
* Is able to limit UDP connections
* Is able to broadcast messages to all connected clients (TCP and or UDP)
* Is able to return all the clients (TCP and UDP)
* Is able to return a UDP connection based on the given TCP connection and vice versa.
* Handles broken connections

With the ServerConnectionContainer you can directly focus on implementing your application, instead of handling events which may occur in some circumstances. Some properties and events may be added, so always check out the [changeset](http://www.indie-dev.at/?page_id=480).

# Create a Server
`ConnectionFactory.CreateServerConnectionContainer(_PORT_, _FLAG_);`

That's it. The _PORT_ placeholder represents the port which should be used to listen to. (TCP) The _FLAG_ placeholder indicates if the server should start listening automatically right after the object has been created.

# Additional Setup
Clients could connect now, but nothing would happen at all. You can apply additional settings to listen to events and to limit stuff.

`serverConnectionContainer.ConnectionLost += (connection, type, reason) => { };`

Will be rised if a connection has been closed. Reasons for a [close](https://github.com/Toemsel/Network/wiki/Close-Reasons).