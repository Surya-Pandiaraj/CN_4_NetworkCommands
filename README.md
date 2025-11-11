### NAME: SURYA P <br>
### REG NO: 212224230280

## EX. No. 4 : EXECUTION OF NETWORK COMMANDS

## AIM :

Use of Network commands in Real Time environment

## Software : 

Command Prompt And Network Protocol Analyzer

## Procedure: 



## Program :

### client.py :

```
import socket
from pythonping import ping

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)
print("Server listening on port 8000...")
c, addr = s.accept()
print(f"Connection from {addr}")

while True:
    try:
        hostname = c.recv(1024).decode('utf-8')
        if not hostname or hostname.lower() == 'exit':
            print("Client disconnected.")
            break
        response = ping(hostname, verbose=False, count=4)
        c.send(str(response).encode('utf-8'))
    except Exception as e:
        c.send(f"Ping failed: {e}".encode('utf-8'))

c.close()
```

### server.py :

```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    ip = input("Enter the website you want to ping (or type 'exit' to quit): ")
    s.send(ip.encode('utf-8'))
    if ip.lower() == 'exit':
        break
    print(s.recv(4096).decode('utf-8'))

s.close()
```

## Output : 

### client.py :



### server.py :


## Result :

Thus Execution of Network commands Performed 
