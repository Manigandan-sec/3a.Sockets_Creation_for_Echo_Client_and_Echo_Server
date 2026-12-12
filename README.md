# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
### client.py
```
import socket

with socket.socket() as client:
    client.connect(("localhost", 7000))
    while True:
        message = input("Client > ")
        if not message:
            break
        client.sendall(message.encode())
        response = client.recv(1024)
        if not response:
            break
        print("Server >", response.decode())


```
### server.py
```
import socket

with socket.socket() as server:
    server.bind(("localhost", 7000))
    server.listen(1)
    print("Waiting for client on localhost:7000...")
    connection, address = server.accept()
    with connection:
        print(f"Connected by {address}")
        while True:
            message = connection.recv(1024)
            if not message:
                break
            connection.sendall(message)


```

## OUPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e44fa4a7-04fc-4ed5-860f-b6a8ae0cc3b3" />



## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
