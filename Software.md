OpenCV modules: https://docs.opencv.org/4.x/modules.html

We use Python to be our primary programming language. 
# Environment and installations
### git
https://git-scm.com/downloads
Common git commands: 
Create a new branch from current branch
```
git checkout -b [new-branch-name]
```
Check local branches that current branch
```
git branch
```
Pull changes from the cloud
```
git pull
```
Commit and push to the cloud
```
git add .
git commit -m "[subject]" -m "[description]"
git push --all
```
* Pull requests
* Merge to branch

### JupyterLab
https://jupyter.org/install
```
pip install jupyterlab
```
Launch and edit code with 
```
jupyter lab
```

### OpenCV
https://opencv.org/get-started/ 
```
pip3 install opencv-python
```

### Tkinter
https://realpython.com/python-gui-tkinter/
GUI framework

# Sample codes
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

