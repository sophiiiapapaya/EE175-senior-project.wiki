## Previous attempts
I tried to `cv2.VideoCapture(file)` the media, pack the data, and send it to the server. This may cause some issues. 

* This approach sends frame-by-frame
1. Only limited frames are transmitted
2. Playback at the server is not entirely synchronized with the client
3. Long runtime

* Video transmission and playback happen simultaneously.  

Some may have resulted from bugs in the program and we could not trace down the lines of code. 

Below is another approach that may solve many issues. However, it needs further development with live streams. 

# Sending .mp4 from client to server
[FTP](https://www.geeksforgeeks.org/file-transfer-protocol-ftp-in-application-layer/) (File Transfer Protocol) is a network protocol for transmitting files between computers over Transmission Control Protocol/Internet Protocol ([TCP/IP](https://www.geeksforgeeks.org/tcp-ip-model/)) connections.

Server.py
```
from socket import socket, gethostname

s = socket()
host = gethostname()
port = 3399
s.bind((host, port))
s.listen(5)
n = 0

while True:
    print("Listening for connections...")
    connection, addr = s.accept()

    try:
        print("Starting to read bytes..")
        buffer = connection.recv(1024)

        with open('video_'+str(n)+'.mp4', "wb") as video:
            n += 1
            i = 0
            while buffer:                
                video.write(buffer)
                print("buffer {0}".format(i))
                i += 1
                buffer = connection.recv(1024)

        print("Done reading bytes..")
        connection.close()

    except KeyboardInterrupt:
        if connection:
            connection.close()
        break

s.close()
```
Client.py
```
#!/usr/bin/python3

from socket import socket, gethostname, SHUT_WR

s = socket()
host = gethostname()
port = 3399

s.connect((host, port))

print("Sending video..")

with open("test.mp4", "rb") as video:
    buffer = video.read()
    print(buffer)
    s.sendall(buffer)

print("Done sending..")
s.close()
```

# References
[Transfer video over sockets from multiple clients](https://pyshine.com/Socket-Programming-with-multiple-clients/)

[Socket programming to send and receive webcam video](https://pyshine.com/Socket-programming-and-openc/)

[Forum: send .mp4 files over sockets in python3](https://stackoverflow.com/questions/54388823/sending-a-mp4-file-over-sockets-in-python3)