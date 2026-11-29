# edge-detection-opencv

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---

## Developed By

- **Name:** A.MUHILAN 
- **Register No:** 212225240092 

---

## Output
<img width="630" height="452" alt="image" src="https://github.com/user-attachments/assets/3fd00939-58fc-44b3-8c57-df00380af047" />

###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map  
<img width="606" height="428" alt="image" src="https://github.com/user-attachments/assets/185f7eeb-ebaa-4b83-a2d4-5fa9ee1c3e92" />

###  Prewitt Edge Detector
- Similar to Sobel but simpler kernel  
- Detects directional edges  
<img width="605" height="425" alt="image" src="https://github.com/user-attachments/assets/845e7124-f3c1-4d98-a53a-02c9b0f9cf9f" />

###  Roberts Edge Detector
- Detects edges using diagonal gradients  
- Sensitive to noise  
<img width="607" height="450" alt="image" src="https://github.com/user-attachments/assets/610b067f-0ddc-42d0-a550-5be4ee269103" />

###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  
<img width="605" height="452" alt="image" src="https://github.com/user-attachments/assets/28660a68-ec4a-4af3-bac7-7cb2e3050189" />

###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  
<img width="605" height="456" alt="image" src="https://github.com/user-attachments/assets/02e35e0b-b696-409b-b1fa-dfae85da8589" />

---

## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
