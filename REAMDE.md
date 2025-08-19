# Multithreading Project (Client-Server)

This project demonstrates a simple multithreaded client-server application in Python using the `socket` and `threading` libraries.

## Files

* **Server.py**: Implements the server that can handle multiple clients simultaneously using threading.
* **Client.py**: Implements the client that connects to the server and exchanges messages.

## How to Run

1. Start the server:

   ```bash
   python Server.py
   ```

2. In a separate terminal, run the client:

   ```bash
   python Client.py
   ```

3. Type messages in the client terminal. The server will echo them back.

4. To disconnect, type:

   ```
   bye
   ```

## Features

* Multithreaded server handles multiple clients.
* Simple message echo between client and server.
* Graceful client disconnection.

## Sample Output

### Server Side

```bash
(.venv) PS C:\Users\jabez\PycharmProjects\Multithreading> python Server.py
Server started
Waiting for client request..
New connection added:  ('127.0.0.1', 49250)
Connection from :  ('127.0.0.1', 49250)
from client This is from Client
```

### Client Side

```bash
(.venv) PS C:\Users\jabez\PycharmProjects\Multithreading> python Client.py
From Server: This is from Client
```
