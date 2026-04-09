# Overview
The goal of this project is to develop a real-time analogue clock synchronizer that minimizes jitter. The system will capture frames at a rate of 10hz and ensure that, despite the clock sources being different, that time is captured and no glitches happen. The project utilizes C libraries and it is designed to run efficiently on the Raspberry Pi 4/5 without requiring additional hardware. The camera used is a Logitech C270 Webcam.

Motivation:

- Gain hands-on experience with embedded systems and real-time image processing.

- Learn to optimize performance on resource-constrained hardware.

![image](https://github.com/user-attachments/assets/7dfd8844-10ec-4af3-b47f-d7f1b05b7cb9)


# Target Build System
I plan to use Buildroot for this project. Buildroot is lightweight and well-suited for creating a minimal Linux system for the Raspberry Pi 4, which is ideal for this image processing application. It allows for easy integration of OpenCV and other necessary libraries.

# Hardware Platform
Hardware Platform: Raspberry Pi 4 (4GB RAM)
Additional Hardware: Logitech C270 Webcam (USB)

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

V4L2 (Video4Linux2): For low-level webcam configuration.

Documentation: https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html

Buildroot: For creating a minimal Linux system for the Raspberry Pi 4.

GitHub: https://github.com/buildroot/buildroot

# Previously Discussed Content
Planning to use assignment3 from the first course as a basis. However, most likely it won't be needed because rpi4 can be configured/built easily from the existing rpi4 deconfig file in buildroot repo.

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

Buildroot Repository will be hosted at [asabbagh4/buildroot-rpi4](https://github.com/asabbagh4/buildroot-rpi4)

rpi4 object tracking code will be hosted in in a repository at [asabbagh4/rpi4-object-tracking](https://github.com/asabbagh4/rpi4-object-tracking)

## Team project members:
Abdul Rahman Alsabbagh: Contributor
Laye Tenumah: Contributor

# Schedule Page
[Project Schedule](https://github.com/users/asabbagh4/projects/1)