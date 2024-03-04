# OpenCV
### Source: [Capture video from camera/file](https://note.nkmk.me/en/python-opencv-videocapture-file-camera/)
```
import cv2 # import OpenCV

# cv2.VideoCapture(PARAM) 
#   from file: 'file_path'
#   camera: 0 => Unlike files, the camera has no current position always returns 0.
cap = cv2.VideoCapture('data/temp/sample_video.mp4')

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

### Real-time video sample from camera
```import cv2
import sys

camera_id = 0
delay = 1
window_name = 'frame'

cap = cv2.VideoCapture(camera_id)

if not cap.isOpened():
    sys.exit()

while True:
    ret, frame = cap.read()
    cv2.imshow(window_name, frame)
    if cv2.waitKey(delay) & 0xFF == ord('q'):
        break

cv2.destroyWindow(window_name)
```

### Pause current video
With reference to [OpenCV Documentation](https://docs.opencv.org/3.4/d7/dfc/group__highgui.html#ga5628525ad33f52eab17feebcfba38bd7) for cv::waitKey(delay), when delay <= 0 will cause to the function to wait infinitely for a key event.
```
import cv2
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
