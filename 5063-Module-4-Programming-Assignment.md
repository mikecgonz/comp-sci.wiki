# Instructions


# Server Vocab
Step | Method | Phone analogy
-- | -- | --
Create | socket.socket() | Get a phone
Claim address | bind((host, port)) | Get a phone number
Start waiting | listen(n) | Turn the ringer on
Take a call | accept() | Pick up
Talk | send() / recv() | Talk / listen
Finish | close() | Hang up



# Code

## Part 1
`````` python
def recv_message(conn):
    header = conn.recv(8)
    version, data_len = struct.unpack(“ii", header)
    data = b""
    while len(data) < data_len:
        chunk = conn.recv(data_len - len(data))
        if not chunk:
            break
        data = data + chunk
    json_string = data.decode()
    return json.loads(json_string)
``````

## Part 2
`````` python
def server_program():
    host = socket.gethostname()
    port = 4444

    server_socket = socket.socket()
    server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    server_socket.bind((host, port))
    server_socket.listen(5)
``````

`````` python
    while True:
        conn, address = server_socket.accept()
        try:
            msg = recv_message(conn)
            retval = make_call(msg)
            send_message(conn, {"status": "OK", "response": retval})
        except Exception:
            send_message(conn, {"status": "ERROR"})
        conn.close()
``````