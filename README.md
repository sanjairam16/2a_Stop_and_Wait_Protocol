# 2a_Stop_and_Wait_Protocol
## AIM 
To write a python program to perform stop and wait protocol
## ALGORITHM
1. Start the program.
2. Get the frame size from the user
3. To create the frame based on the user request.
4. To send frames to server from the client side.
5. If your frames reach the server it will send ACK signal to client
6. Stop the Program
## PROGRAM
<h2>client.py
</h2>
<code>
  import socket

s = socket.socket()
s.connect(('localhost', 8001))

while True:
    data = s.recv(1024).decode()
    if not data or data.strip().lower() == "quit" or data.endswith(":quit"):
        print("Exiting client...")
        break
    print(data)
    s.send("Acknowledgement Received from the client".encode())

s.close()

</code>
<h2>server.py</h2>
<code>
  import socket
s=socket.socket()
s.bind(('localhost', 8001))
s.listen(5)
c,addr=s.accept()
while True:
    i=input("Enter a sequence number ")
    c.send(i.encode())
    if(i=="quit"):
        break
    
    else:
        ack=c.recv(1024).decode()   
        if ack:
            print(ack)
            continue
        else:
            c.close()
            break
</code>
## OUTPUT
<img width="1920" height="1080" alt="Screenshot 2026-12-07 145556" src="https://github.com/user-attachments/assets/172fd39b-7145-424f-9c32-c9c2c1d1044e" />

## RESULT
Thus, python program to perform stop and wait protocol was successfully executed.
