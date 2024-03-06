# OpenCV
### Source: [Capture video from camera/file](https://note.nkmk.me/en/python-opencv-videocapture-file-camera/)

`file_path = 0` Pass 0 in `cv2.VideoCapture(file_path)` to start livestreams. Unlike files, the camera has no current position always returns 0.


`file_path = 'data/temp/sample_video.mp4'` Pass in a file path to playback the opened/prerecorded file

```Python
import cv2 # OpenCV

cap = cv2.VideoCapture(file_path)

...

# set the window with WINDOW_NAME full screen
cv2.namedWindow("WINDOW_NAME", cv2.WND_PROP_FULLSCREEN)
cv2.setWindowProperty("WINDOW_NAME", cv2.WND_PROP_FULLSCREEN, cv2.WINDOW_FULLSCREEN)

# create window 
cv2.imshow("WINDOW_NAME", frame)

# wait for entry
key = cv2.waitKey(1) & 0xFF

# quit if user enters q
if key == ord('q'):
    break
```

### Pause current video
With reference to [OpenCV Documentation](https://docs.opencv.org/3.4/d7/dfc/group__highgui.html#ga5628525ad33f52eab17feebcfba38bd7) for cv::waitKey(delay), when delay <= 0 will cause to the function to wait infinitely for a key event.
```Python
cap = cv2.VideoCapture(0) # getting video from webcam
while cap.isOpened():
    ret, img = cap.read()

    cv2.imshow("Frame",img)

    key = cv2.waitKey(1)
    if key == ord('q'):
        break
    if key == ord('p'):
        cv2.waitKey(-1) #wait until any key is pressed
cap.release()
cv2.destroyAllWindows()
```
# Socket 
*Client-server communication*

The server socket listens to incoming connection. (Raspberry Pi 4 in our project)

The client socket(s) connect to the server with specific IP_address and the same port. (Operator control station in out project)
### Client.py
```Python
import socket

# Create a client socket
client_socket = socket.socket()


```
# Tkinter
One of the native Python GUI frameworks. Flexible and style matches OS. 

* Frame
* Scrollbar
* Button
* Listbox
* Label

### Widget: Frame
```Python
import tkinter as tk

frame = tk.Frame(master=parent, text="")
frame.pack(expand=tk.True/False, fill=tk.NONE/X/Y/BOTH, side=tk.TOP/BOTTOM/LEFT/RIGHT)
```