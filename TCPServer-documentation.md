# TCPServer documentation 

## `connect_client` reloading
Args: `sock: socket.socket`

Returns: `ConnectedClient` instance

## `disconnect_client` reloading
Args: `client: ConnectedClient`

Returns: None

## `on_receive` reloading
Args: `data: bytes, client: ConnectedClient`

Returns: `bytes` instance 

## `on_send` reloading
Args: `client: ConnectedClient`

Returns: `bytes` instance