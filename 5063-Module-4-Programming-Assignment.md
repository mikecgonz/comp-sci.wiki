# Instructions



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