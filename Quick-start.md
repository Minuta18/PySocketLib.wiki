# Welcome to PySocketLib quick start
You will create simple echo-server

## Creating project
Create files with following structure:
```
.
├── Client
│   └── Main.py
└── Server
    └── Main.py
```

## Server
First, create class `EchoServer`, which is overloading `TCPServer`:

```python
from PySocketLib.Server import TCPServer
from PySocketLib.Client import ConnectedClient, ConnectedTCPClient
import socket

class EchoServer(TCPServer):
    def on_connect(self, client: ConnectedTCPClient):
        ...
    
    def on_disconnect(self, client: ConnectedTCPClient):
        ...
    
    def on_send(self, data: bytes):
        ...

    def on_receive(self, data: bytes):
        ...

if __name__ == '__main__':
    server = EchoServer(('127.0.0.1', 3000))
    
    ...
```

Methods:
`connect_client` - Actions to do when client connects
`disconnect_client` - Actions to do when client disconnects
`on_receive` - Actions to do when server receives message from client
`on_send` - Actions to do when server sends message to client

Added some functionality:
```python
from PySocketLib.Server import TCPServer
from PySocketLib.Client import ConnectedClient, ConnectedTCPClient
import socket

class EchoServer(TCPServer):
   def on_connect(self, client: ConnectedClient):
        print(f'Connected client {client.addr}')
        return client
    
    def on_disconnect(self, client: ConnectedClient):
        print(f'Disconnected client {client.addr}')
        return client
    
    def on_send(self, data: bytes):
        print(f'sent data: {data}')
        return data

    def on_receive(self, data: bytes):
        print(f'received data: {data}')
        return data

if __name__ == '__main__':
    server = EchoServer(('127.0.0.1', 3000)) # Creating server on localhost, port - 3000
    
    while True:
        server.proceed() # Accepting last messages

        for msg in server.get_messages_from_clients(): # Getting messages list
            server.send(msg.content, server.get_client_by_addr(msg.from_)) # Replying to client

        server.clear_messages() # Deleting messages list
```

## Client

Let's create simple client, which input something from user and send it to server:

```python
from PySocketLib.Client import TCPClient

class TestClient(TCPClient):
    def on_receive(self, data: bytes):
        print('Server: ' + str(data)) # print server's output

        return super().on_receive(data)
    
if __name__ == '__main__':
    cl = TestClient(('127.0.0.1', 3000))
    while True:
        cl.send(bytes(input('You: '), encoding='utf-8')) # sending text to server
        cl.proceed()
```

## Result

Server output:
```
Connected client ('127.0.0.1', 43102)
Received data: b'Test message 123'
Sent data: b'Test message 123'
Received data: b'\xd0\x94\xd1\x80\xd1\x83\xd0\xb3\xd0\xbe\xd0\xb5 \xd1\x81\xd0\xbe\xd0\xbe\xd0\xb1\xd1\x89\xd0\xb5\xd0\xbd\xd0\xb8\xd0\xb5'
Sent data: b'\xd0\x94\xd1\x80\xd1\x83\xd0\xb3\xd0\xbe\xd0\xb5 \xd1\x81\xd0\xbe\xd0\xbe\xd0\xb1\xd1\x89\xd0\xb5\xd0\xbd\xd0\xb8\xd0\xb5'
Disconnected client ('127.0.0.1', 43102)
^C
```

Client output:
```
You: Test message 123
Server: b'Test message 123'
You: Другое сообщение
Server: b'\xd0\x94\xd1\x80\xd1\x83\xd0\xb3\xd0\xbe\xd0\xb5 \xd1\x81\xd0\xbe\xd0\xbe\xd0\xb1\xd1\x89\xd0\xb5\xd0\xbd\xd0\xb8\xd0\xb5'
You: ^C
```