# -WORKSHOP-3-Canny-Edge-Detection

# **DIGITAL_IMAGE_PROCESSING_WS3**

# **Experiment: Gaussian Blur and Canny Edge Detection Using OpenCV**

## **Student Details**

**Name:** Manoj kumar S

**Registration Number:** 212223240082

**Date:** 07-12-2026

## **1. Aim**

To apply Gaussian Blur to an input image to reduce noise and perform Canny Edge Detection to identify the edges and boundaries of objects in the image.

## **2. Software Requirements**

- Python
- OpenCV (`cv2`)
- Matplotlib
- NumPy (optional for this implementation)

## **3. Libraries Used**

```python
import cv2
import matplotlib.pyplot as plt
```

## **4. Theory**

### **Gaussian Blur**

Gaussian Blur is an image-smoothing technique used to reduce noise and unnecessary details in an image. It applies a Gaussian filter to the image using a kernel.

In this experiment, a 5 × 5 Gaussian kernel with a standard deviation of 1.4 is used.

**Function:**

```python
cv2.GaussianBlur(image, (5, 5), 1.4)
```

### **Canny Edge Detection**

Canny Edge Detection is an image-processing algorithm used to identify edges and boundaries in an image.

It uses gradient information and two threshold values to identify strong and weak edges.

In this experiment:

- Lower threshold = 180
- Upper threshold = 200

**Function:**

```python
cv2.Canny(blurred, 180, 200)
```

## **5. Procedure**

1. Import the required libraries, OpenCV and Matplotlib.
2. Read the input image using `cv2.imread()`.
3. Display the original image using Matplotlib.
4. Apply Gaussian Blur to reduce image noise.
5. Display the Gaussian-blurred image.
6. Apply Canny Edge Detection to identify image boundaries.
7. Display the detected edges in grayscale.
8. Compare the original image, blurred image, and edge-detected image using subplots.

## **6. Algorithm**

1. Start.
2. Read the input image.
3. Display the original image.
4. Apply Gaussian Blur with a 5 × 5 kernel and sigma value of 1.4.
5. Apply Canny Edge Detection with thresholds 180 and 200.
6. Display the edge-detected image.
7. Compare all three images.
8. Stop.

## **PYTHON PROGRAM:**

## **Code:**

```python
import cv2
import matplotlib.pyplot as plt
```

## **Code:**

```python
image = cv2.imread(r"C:\Users\acer\Downloads\dog.jpeg")
```

## **Code:**

```python
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
```

## **Output:**
<img width="832" height="561" alt="Screenshot 2026-12-07 193621" src="https://github.com/user-attachments/assets/0b77a1f7-d1f5-4842-8654-1e8c29cbc888" />


## **Code:**

```python
# Apply Gaussian Blur to reduce noise
blurred = cv2.GaussianBlur(image, (5, 5), 1.4)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
```

## **Output:**

<img width="842" height="568" alt="Screenshot 2026-12-07 193801" src="https://github.com/user-attachments/assets/259d258a-e925-4a31-bc9b-7518c83a765b" />

## **Code:**

```python
# Apply Canny Edge Detection
# Canny edge detection
edges = cv2.Canny(blurred, threshold1=180, threshold2=200)

plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
```

## **Output:**

<img width="842" height="575" alt="Screenshot 2026-12-07 193956" src="https://github.com/user-attachments/assets/6398f54d-248c-4e07-965a-69e32ec8dbed" />

## **Code:**

```python
# Comparison of Images
plt.figure(figsize=(12, 4))

plt.subplot(1, 3, 1)
plt.imshow(image[:,:,::-1])
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 3, 2)
plt.imshow(blurred[:,:,::-1])
plt.title("Gaussian Blurred")
plt.axis("off")

plt.subplot(1, 3, 3)
plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")

plt.tight_layout()
plt.show()
```

## **Output:**

<img width="1483" height="312" alt="Screenshot 2026-12-07 194057" src="https://github.com/user-attachments/assets/766a389c-2b10-4b9a-a896-bd0f878656d0" />

## **7. Output**

The experiment produces three results:

- **Original Image:** Displays the input image.
- **Gaussian Blurred Image:** Displays the smoothed image after noise reduction.
- **Canny Edge Detection:** Displays the detected edges and boundaries.

## **8. Result**

Thus, Gaussian Blur was successfully applied to the input image to reduce noise, and Canny Edge Detection was performed to identify the edges and boundaries of objects. The original, blurred, and edge-detected images were successfully displayed and compared.

## **9. Conclusion**

This experiment demonstrates how Gaussian smoothing improves image quality for edge detection and how the Canny algorithm extracts important structural information from an image.

---

