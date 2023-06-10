# TCPServer documentation 

### `connect_client` reloading
Args: `sock: socket.socket`

Returns: `ConnectedClient` instance

### `disconnect_client` reloading
Args: `client: ConnectedClient`

Returns: None

### `on_receive` reloading
Args: `data: bytes, client: ConnectedClient`

Returns: `bytes` instance 

### `on_send` reloading
Args: `client: ConnectedClient`

Returns: `bytes` instance

## IPv6 support
To use IPv6 you need host, port, flowinfo, scope_id:

```python
server = MyServer(('', 3000, 0, 0)) # IPv6 server
cl = MyClient(('', 3000, 0, 0)) # IPv6 client
```