# Image Capture and Video Processing Using OpenCV

---

## Aim

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

1. Write the frame as a JPG file  
2. Display the video  
3. Display the video by resizing the window  
4. Rotate and display the video  

---

## 🛠️ Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.

---

## 💻 Program

### Developed By:
**Name:** Sairam V

### Register No: 212225230237
```
# Import required libraries
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time
cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("rosh pic.jpg", frame)
cap.release()
# Display the captured frame using Matplotlib
captured_image = cv2.imread('rosh pic.jpg')
# To Display the video 
plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()

# Display the video by resizing the window
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
# Rotate and display the video
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()
cap = cv2.VideoCapture(0)

for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)

cap.release()



```
---

## Output

### i) Write the frame as JPG image
Captured image is saved as `captured_image.jpg`


<img width="519" height="384" alt="image" src="https://github.com/user-attachments/assets/7d8b267f-ec81-4171-aafa-e5e55967971b" />

### ii) Display the video
Live webcam video is displayed

<img width="1313" height="392" alt="image" src="https://github.com/user-attachments/assets/b53a8fdb-9060-4110-a17f-92dae39905af" />

### iii) Display the video by resizing the window
Video is shown in resized resolution (640 × 480)
<img width="1211" height="406" alt="image" src="https://github.com/user-attachments/assets/14002e5c-0438-47ae-824d-e3cdf95ea4e8" />

### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)
<img width="1286" height="431" alt="image" src="https://github.com/user-attachments/assets/45380c87-6bc8-4fa2-ad2b-093d69c502ad" />

---

## Result
Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and
rotating are performed using OpenCV.

Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and rotating are performed using OpenCV.
