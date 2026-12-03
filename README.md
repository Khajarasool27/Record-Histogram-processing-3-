# Experiment 3: Histogram of an Image

### Name: B. khaja rasool
### Reg.no: 212224230040

## Aim
To calculate and plot the histogram of an image and perform histogram equalization using Python, OpenCV, NumPy, and Matplotlib to improve image contrast.

## Objectives
- To read and display grayscale and color images.
- To plot the histogram of an image.
- To perform histogram equalization on a grayscale image.
- To improve the contrast of a color image using the HSV color space.
- To compare original and equalized images and their histograms.

## Algorithm
1. Start the program.
2. Import OpenCV, NumPy, and Matplotlib libraries.
3. Read the input image in grayscale mode.
4. Display the original grayscale image.
5. Calculate and plot the grayscale image histogram.
6. Apply histogram equalization using `cv2.equalizeHist()`.
7. Plot the equalized histogram and display the equalized image.
8. Read the input image in color mode.
9. Convert the color image from BGR to HSV color space.
10. Apply histogram equalization to the Value (V) channel.
11. Convert the processed image back to BGR color space.
12. Display the equalized color image and its histogram.
13. Compare the original and equalized images and histograms.
14. Stop the program.

## Program

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read the image in grayscale
img = cv2.imread('My_Image.png', cv2.IMREAD_GRAYSCALE)

# Display the original grayscale image
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()

# Plot the original histogram
plt.hist(img.ravel(), 256, range=[0, 256])
plt.title('Original Image')
plt.show()

# Perform histogram equalization
img_eq = cv2.equalizeHist(img)

# Plot the equalized histogram
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Equalized Histogram')
plt.show()

# Display the equalized grayscale image
plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()

# Read the image in color
img = cv2.imread('My_Image.png', cv2.IMREAD_COLOR)

# Convert BGR to HSV
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

# Equalize the Value channel
img_hsv[:, :, 2] = cv2.equalizeHist(img_hsv[:, :, 2])

# Convert HSV back to BGR
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)

# Display the equalized color image
plt.imshow(img_eq[:, :, ::-1])
plt.title('Equalized Image')
plt.show()

# Plot the histogram of the equalized color image
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Histogram Equalized')
plt.show()

# Compare original and equalized color images
plt.figure(figsize=(20, 10))

plt.subplot(221)
plt.imshow(img[:, :, ::-1])
plt.title('Original Color Image')

plt.subplot(222)
plt.imshow(img_eq[:, :, ::-1])
plt.title('Equalized Image')

plt.show()

# Compare the original and equalized histograms
plt.figure(figsize=[15, 4])

plt.subplot(121)
plt.hist(img.ravel(), 256, range=[0, 256])
plt.title('Original Image')

plt.subplot(122)
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Histogram Equalized')

plt.show()
```

### OUTPUT:
<img width="1691" height="518" alt="image" src="https://github.com/user-attachments/assets/9295cdc0-a695-44c7-a31f-2ffce6b24a2f" />
<img width="1695" height="585" alt="image" src="https://github.com/user-attachments/assets/7d0865eb-497d-41e6-b1ae-630157eb781b" />
<img width="1695" height="610" alt="image" src="https://github.com/user-attachments/assets/ee935cb9-8097-4921-868d-9bc379076d65" />
<img width="1711" height="505" alt="image" src="https://github.com/user-attachments/assets/ff7f5790-8e51-4e4a-b5ba-ce0e356ed64d" />
<img width="1683" height="521" alt="image" src="https://github.com/user-attachments/assets/aa3288f7-c2a7-4d92-b216-1c95abfe489d" />
<img width="1701" height="562" alt="image" src="https://github.com/user-attachments/assets/80661150-489c-4f75-b285-3d589a7dbe2a" />
<img width="1707" height="543" alt="image" src="https://github.com/user-attachments/assets/9719f8f1-e7c8-45cd-8dfb-177a3b02422a" />
<img width="1771" height="535" alt="image" src="https://github.com/user-attachments/assets/7a2a5840-91c1-4d57-a4e8-cde04497741c" />

## Result
The histogram of the input image was plotted, and histogram equalization was performed on both grayscale and color images. The original and equalized images and their histograms were displayed for comparison. In the color image, equalization was applied to the Value channel in HSV color space to improve contrast while retaining the color information.
