# **DIGITAL IMAGE PROCESSING – WORKSHOP 3**

## **Experiment: YOLOv8 Object Detection Using Laptop Camera**

### **Student Details**

**Name:** Vikamuhan Reddy\
**Registration Number:** 212223240181

---

### **1. Aim**

To access the laptop camera using OpenCV, capture an image after a 5-second delay, and perform real-time object detection using the YOLOv8 model.

---

### **2. Software & Hardware Requirements**

* **Hardware:** Laptop with integrated or external Webcam
* **Platform:** Anaconda Navigator & Jupyter Notebook
* **Programming Language:** Python 3.x
* **Libraries:** `ultralytics`, `opencv-python` (`cv2`), `matplotlib`

---

### **3. Libraries Used**

```python
import cv2
import time
import matplotlib.pyplot as plt
from ultralytics import YOLO
```

---

### **4. Theory**

#### **OpenCV Video Capture (`cv2.VideoCapture`)**

OpenCV provides the `VideoCapture(0)` interface to connect to the default system webcam. Introducing a short time delay (`time.sleep(5)`) before capturing a frame allows the camera sensor to stabilize auto-exposure and focus while giving the user time to position the scene.

#### **YOLOv8 Object Detection**

YOLOv8 (You Only Look Once, version 8) is a real-time, single-stage deep learning object detection model developed by Ultralytics. Unlike two-stage detectors, YOLOv8 divides an image into a grid and predicts bounding boxes, objectness scores, and class probabilities simultaneously in a single forward pass. In this experiment, the lightweight nano model (`yolov8n.pt`) is used for fast CPU/GPU inference.

---

### **5. Procedure**

 1. Launch Jupyter Notebook via Anaconda Navigator.
 2. Install and import the required libraries (`ultralytics`, `cv2`, `time`, `matplotlib`).
 3. Initialize the laptop camera using `cv2.VideoCapture(0)`.
 4. Wait for 5 seconds and capture a single frame using `cap.read()`.
 5. Release the camera resource using `cap.release()`.
 6. Save and display the original captured image using Matplotlib.
 7. Load the pre-trained `yolov8n.pt` model and run inference on the captured frame.
 8. Extract the annotated image containing bounding boxes and confidence labels using `results[0].plot()`.
 9. Save and display the final detected output image.
10. Repeat steps 3–9 across three different scenes.

---

### **6. Algorithm**

 1. **Start.**
 2. Initialize laptop camera (`index = 0`).
 3. Pause execution for 5 seconds.
 4. Capture a frame from the camera feed and release the camera.
 5. Save and display the original captured image.
 6. Load the YOLOv8 nano model (`yolov8n.pt`).
 7. Perform object detection on the captured image.
 8. Generate and save the annotated image with bounding boxes and class labels.
 9. Display the final detected output.
10. **Stop.**

---

### **7. Python Program**

#### **Step 1: Install Dependencies (Run Once)**

```python
!pip install ultralytics opencv-python matplotlib
```

#### **Step 2: Import Libraries**

```python
import cv2
import time
import matplotlib.pyplot as plt
from ultralytics import YOLO
```

#### **Step 3: Access Camera, Wait 5 Seconds & Capture Image**

```python
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Error: Could not access the laptop camera.")
else:
    print("Camera initialized. Capturing image in 5 seconds...")
    time.sleep(5)
    ret, frame = cap.read()
    cap.release()
```

#### **Step 4: Save and Display Original Captured Image**

```python
if ret:
    cv2.imwrite("captured_scene_1.jpg", frame)
    
    plt.figure(figsize=(8, 6))
    plt.imshow(frame[:, :, ::-1])
    plt.title("Original Captured Image - Scene 1")
    plt.axis("off")
    plt.show()
```

#### **Step 5: Apply YOLOv8 Object Detection**

```python
    model = YOLO("yolov8n.pt")
    results = model(frame)
```

#### **Step 6: Save and Display Detected Output**

```python
    annotated_frame = results[0].plot()
    cv2.imwrite("detected_scene_1.jpg", annotated_frame)
    
    plt.figure(figsize=(8, 6))
    plt.imshow(annotated_frame[:, :, ::-1])
    plt.title("YOLOv8 Detected Objects - Scene 1")
    plt.axis("off")
    plt.show()
else:
    print("Error: Failed to capture frame.")
```

---

### **8. Output**

The experiment produces two images per scene across three distinct scenes:

* **Original Captured Images (`captured_scene_1.jpg`, `_2.jpg`, `_3.jpg`):** Raw frames captured directly from the laptop webcam after a 5-second delay.
* **YOLOv8 Output Images (`detected_scene_1.jpg`, `_2.jpg`, `_3.jpg`):** Annotated images displaying bounding boxes, detected object class names, and confidence scores.

*(Paste your Jupyter Notebook output screenshots for Scene 1, Scene 2, and Scene 3 here)*

---

### **9. Result**

Thus, the laptop camera was successfully accessed using OpenCV, images were captured after a 5-second delay across three different scenes, and objects within each scene were accurately detected and labeled using the YOLOv8 model.

---

### **10. Conclusion**

This experiment demonstrates seamless integration between OpenCV video capture and deep learning-based object detection using YOLOv8, highlighting real-time inference speed and multi-object localization accuracy in live camera scenes.