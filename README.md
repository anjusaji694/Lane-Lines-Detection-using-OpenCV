# Lane-Lines-Detection-using-OpenCV

## Project Overview

Lane Lines Detection is a Computer Vision project developed using Python and OpenCV. The main objective is to identify and detect road lane markings from images and video streams.

This project uses image processing techniques to identify white and yellow lane markings, detect road edges, and draw clear lane boundaries on the original road images and videos.

##  Objectives

- Detect white and yellow lane markings on roads.
- Apply image processing techniques to identify road boundaries.
- Detect lane lines from individual images.
- Process video streams and highlight detected lane lines.
- Understand the practical applications of Computer Vision using Python.

##  Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- MoviePy
- Jupyter Notebook

##  Project Workflow

The project follows these image processing steps:

**1. Image Loading**
- Load road images from the test images directory.
- Display the original images for analysis.

**2. Color Selection**
- Apply RGB, HSV, and HSL color spaces.
- Identify white and yellow lane markings.
- Use HSL color selection for further processing.

**3. Canny Edge Detection**
- Convert images into grayscale.
- Apply Gaussian smoothing to reduce noise.
- Use Canny Edge Detection to identify edges.

**4. Region of Interest (ROI)**
- Apply a polygon mask to focus on the road area.
- Remove unnecessary edges outside the selected region.

**5. Hough Transform**
- Apply Probabilistic Hough Line Transform.
- Detect line segments representing road lane markings.

**6. Lane Line Averaging and Extrapolation**
- Separate left and right lane lines based on their slopes.
- Calculate weighted average slope and intercept.
- Extrapolate lane lines to represent the road boundaries.

**7. Video Processing**
- Apply the complete lane detection pipeline to video frames.
- Draw detected lane lines on the original video.
- Generate processed output videos.



##  Results

The project demonstrates lane line detection on road images and video streams.

The output highlights detected left and right lane boundaries using image processing techniques.

##  Key Learnings

- Understanding different color spaces (RGB, HSV, and HSL).
- Image preprocessing and noise reduction.
- Canny Edge Detection.
- Region of Interest masking.
- Hough Line Transform.
- Lane line averaging and extrapolation.
- Applying Computer Vision techniques to video processing.



