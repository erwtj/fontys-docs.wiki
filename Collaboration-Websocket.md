In order for two clients to be able to edit a document at the same time, websockets need to be used. Websockets allow for continuous, keep alive connections, during which data can be exchanged between server and client. 

# Communication process
Sockets communicate by sending and receiving data with multiple connected clients. Whenever a client connects, it adds this client to a room based on which document they're connecting from. This allows the socket server to send any changes a client makes to all other connected clients. 

![Socket Diagram](https://github.com/ikno-the-box-guy/fontys-docs/wiki/img/Socket.png)

When a client disconnects, be it expected or unexpected, they are automatically removed from the room. 

# Asynchronous (de)serialization
The **async repo** serves as the intermediary between the application and the [document database](https://github.com/ikno-the-box-guy/fontys-docs/wiki/Document-Backend#database), handling the reading and writing of document contents.

When a client connects to a room for the first time, the async repo retrieves the document contents from the database. This process is non-blocking: the client connection can be established immediately, and the document contents are sent over the WebSocket once they have finished loading.

Similarly, writing to the database is handled asynchronously. If no changes are made to the document contents for over a second, the WebSocket tries saving to the database. This operation does not interfere with active connections: clients in the room can continue sending and receiving updates while the document is being saved in the background.