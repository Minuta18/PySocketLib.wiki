# TCPClient

`TCPClient` - Socket client which works on TCP protocol

## Method list

### `__init__(addr: tuple, package_size: int=1024, use_ipv6=False)`
Constructor. Args meaning:
- `addr` - tuple with addr and port **of server**. use use_ipv6=True, to use ipv6 protocol
- `package_size` - max number of bytes in one package 1024 by default

### `__del__`
Destructor

### `proceed()`
Updates server.

### `get_messages() -> list[Message]`
Returns list of all saved messages.

### `get_messages_from_clients() -> list[Message]`
Returns all saved messages sent to server

### `get_messages_from_server() -> list[Message]`
Returns all saved messages sent to clients

### `clear_messages()`
Removes saved messages

### `on_send(data: bytes) -> bytes`
Edit data to send

### `on_receive(data: bytes) -> bytes`
Edit received data

### `send(data: bytes)`
Send data to server

### `get_date()`
Returns time to set it in messages