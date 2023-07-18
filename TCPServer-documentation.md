# TCPServer documentation 

`TCPServer` - Socket server which works on TCP protocol

![Image from wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#/media/File:TCP_CLOSE.svg)
<img src="https://en.wikipedia.org/wiki/Transmission_Control_Protocol#/media/File:TCP_CLOSE.svg">

## Method list

### `__init__(addr: tuple, package_size: int=1024)`
Constructor. Args meaning:
- `addr` - tuple with addr and port. use use_ipv6=True, to use ipv6 protocol
- `package_size` - max number of bytes in one package 1024 by default

### `__del__`
Destructor

### `_connect_client(sock: socket.socket) -> ConnectedTCPClient`
Connects client by socket. Args:
`- sock` - socket to connect
**Warning:** internal function

### `_disconnect_client(client: ConnectedTCPClient)`
Disconnects client. Args:
- `client` - connected client
**Warning:** internal function

### `send(data: bytes, client: ConnectedTCPClient) -> Message`
Send information to connected client. Return message. Args:
- `data` - information to send
- `client` - connected client

### `proceed()`
Updates server.

### `get_addr() -> tuple`
Returns address and port.

### `get_messages() -> list[Message]`
Returns list of all saved messages.

### `get_messages_from_clients() -> list[Message]`
Returns all saved messages sent to server

### `get_messages_from_server() -> list[Message]`
Returns all saved messages sent to clients

### `clear_messages()`
Removes saved messages

### `get_client_by_addr(addr: tuple) -> ConnectedTCPClient`
Returns connected clients by given address

### `on_send(data: bytes) -> bytes`
Edit data to send

### `on_receive(data: bytes) -> bytes`
Edit received data

### `on_disconnect(client: ConnectedTCPClient)`
Actions to do when client disconnects

### `on_connect(client: ConnectedTCPClient)`
Actions to do when client connects

### `get_date()`
Returns time to set it in messages