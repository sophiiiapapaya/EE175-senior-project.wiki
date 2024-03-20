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

## Server.py (Raspberry Pi 4 or other devices)
```Python3
import socket

def main():
...
    message = receive_message(client_socket) # get filename from client

    # if not receiving from client
    # close all windows and client socket
    if not message:
        time.sleep(1)
        stop_thread = True
        black_scrn.join()
        cv2.destroyAllWindows()
        client_socket.close()
        print("lose connection")
        break
    
    # split the message and save to an array
    msg = message.split()
                
    # The message would either start with "Sending" or "Playing" 
    # followed by filename (with extension)
    if msg[0] == "Sending":
        # Save received file.
        file_name = msg[1] 
        file_data = receive_file(client_socket)  # unpack binary data sent from client     
        save_file(file_data, file_name) # write file(s) to current directory

        recv_msg = f"{file_name} saved"
        client_socket.sendall(recv_msg.encode('utf-8')) # confirm file received and saved
...
```
Receives video path from client. File path is set to relative path '/sample-media/filename.mp4'). Therefore, file needs to be saved in the same relative directory. 
```Python3
def receive_file(client_socket):
    data = b""
    payload_size = struct.calcsize("Q")

    while len(data) < payload_size:
        packet = client_socket.recv(4*1024)  # Receiving data
        if not packet:
            break
        data += packet

    packed_msg_size = data[:payload_size]
    data = data[payload_size:]
    msg_size = struct.unpack("Q", packed_msg_size)[0]
        
    while len(data) < msg_size:
        data += client_socket.recv(4 * 1024)

    frame_data = data[:msg_size]
    # data = data[msg_size:]

    # Deserialize frame
    # frame = pickle.loads(frame_data)  

    return frame_data

def save_file(file_data, file_name):
    with open(file_name, 'wb') as file:
        file.write(file_data)
    print(f"File received and saved as {file_name}")  
```

```Python
video_path = receive_video_path(client_socket)
cap = cv2.VideoCapture(video_path)
```
## Client.py (operator control station)
```Python
#!/usr/bin/python3

from socket import socket, gethostname, SHUT_WR

s = socket()
host = gethostname()
port = 12345

s.connect((host, port))

print("Sending video..")

with open("test.mp4", "rb") as video:
    buffer = video.read()
    print(buffer)
    s.sendall(buffer)

print("Done sending..")
s.close()
```
Within `def pb_action(self)`:
```Python
# import os

# Get file path from cloud_file array
self.sending_path = self.cloud_file.get_files()[index]   
 
# Path 
path = self.sending_path
              
# Path of Start directory 
start = os.curdir

self.relative_path = os.path.relpath(path, start) 

print(path)
# /Users/sophiawu/Documents/GitHub/EE175-senior-project/sample-media/sample-vid-3.mp4

print(start)
# /Users/sophiawu/Documents/GitHub/EE175-senior-project/

print(self.relative_path)
# sample-media/sample-vid-3.mp4
            
file_name, file_type = self.get_filename_ext(self.relative_path)
```
Relative path sent to server within `def send_to_end_device(self)`:
```Python
# import cv2

self.client_socket.sendall(self.relative_path.encode('utf-8'))
            
cap = cv2.VideoCapture(self.relative_path)
```

# References
[Transfer video over sockets from multiple clients](https://pyshine.com/Socket-Programming-with-multiple-clients/)

[Socket programming to send and receive webcam video](https://pyshine.com/Socket-programming-and-openc/)

[Forum: send .mp4 files over sockets in python3](https://stackoverflow.com/questions/54388823/sending-a-mp4-file-over-sockets-in-python3)