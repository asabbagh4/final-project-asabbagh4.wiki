# Overview
The goal of this project is to develop a real-time object detection and tracking system using a Raspberry Pi 4 and a Logitech C270 webcam. The system will detect and track a specific object (e.g., a colored ball, face, or custom object) in a live video stream and display the results on an HDMI monitor. The project leverages OpenCV for image processing and object detection, and it is designed to run efficiently on the Raspberry Pi 4 without requiring additional hardware.

Motivation:

- Gain hands-on experience with embedded systems and real-time image processing.

- Explore computer vision techniques like object detection and tracking.

- Learn to optimize performance on resource-constrained hardware.

![image](https://github.com/user-attachments/assets/7dfd8844-10ec-4af3-b47f-d7f1b05b7cb9)


# Target Build System
I plan to use Buildroot for this project. Buildroot is lightweight and well-suited for creating a minimal Linux system for the Raspberry Pi 4, which is ideal for this image processing application. It allows for easy integration of OpenCV and other necessary libraries.

# Hardware Platform
Hardware Platform: Raspberry Pi 4 (4GB RAM)
Additional Hardware: Logitech C270 Webcam (USB), HDMI Monitor

Support Details:

The Raspberry Pi 4 is a powerful single-board computer capable of handling real-time image processing tasks.
The Logitech C270 webcam is compatible with the Raspberry Pi and provides a 720p video stream, which is sufficient for this project.
No additional hardware (e.g., AI accelerators) is required.

I already own this hardware.

Documentation:

Raspberry Pi 4 Documentation: https://www.raspberrypi.com/documentation/

Logitech C270 Webcam Compatibility: https://www.raspberrypi.com/documentation/accessories/camera.html

# Open Source Projects Used
OpenCV: For image processing, object detection, and tracking.

GitHub: https://github.com/opencv/opencv

V4L2 (Video4Linux2): For low-level webcam configuration (if needed).

Documentation: https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html

Buildroot: For creating a minimal Linux system for the Raspberry Pi 4.

GitHub: https://github.com/buildroot/buildroot

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
New Content
Real-Time Object Detection and Tracking:

Techniques like color-based detection, Haar Cascades, and lightweight ML models (e.g., MobileNet SSD).

Tracking algorithms like MeanShift and CamShift.

Performance Optimization:

Reducing frame resolution, frame rate, and using multi-threading to improve performance on the Raspberry Pi 4.

OpenCV Integration with Buildroot:

Cross-compiling OpenCV for the Raspberry Pi 4 using Buildroot.

# Shared Material
I will reuse the Buildroot configuration from previous assignments to set up the Raspberry Pi 4 environment.

# Source Code Organization
TBD: Modify the content below:

Buildroot Repository will be hosted at https://github.com/[asabbagh4/buildroot-rpi4](https://github.com/asabbagh4/buildroot-rpi4)

rpi4 object tracking code will be hosted in in a repository at https://github.com/[asabbagh4/rpi4-object-tracking](https://github.com/asabbagh4/rpi4-object-tracking)

## Team project members:
Abdul Alsabbagh: Sole contributor

# Schedule Page
[Project Schedule](https://github.com/cu-ecen-aeld/final-project-asabbagh4/wiki/Project-Schedule)