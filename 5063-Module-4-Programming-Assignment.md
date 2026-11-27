# Instructions



# Code

## Part 1
`````` python
def recv_message(conn):
   # Step 1: read the 8-byte header
   header = conn.recv(8)

   # Step 2: unpack it into two integers
   version, data_len = struct.unpack(“ii", header)

   # Step 3: read exactly data_len bytes (loop, since recv may return less)
   data = b""
   while len(data) < data_len:
      chunk = conn.recv(data_len - len(data))
      if not chunk:
         break
      data = data + chunk

   # Step 4: bytes → text → dictionary
   json_string = data.decode()
   return json.loads(json_string)
``````