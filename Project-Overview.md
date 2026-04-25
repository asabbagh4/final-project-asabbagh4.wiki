# Overview
The goal of this project is to develop a real-time analogue clock synchronizer that minimizes jitter. The system will capture frames at a rate of 10hz and ensure that, despite the clock sources being different, that time is captured and no glitches happen. The project utilizes C libraries and it is designed to run efficiently on the Raspberry Pi 4/5 without requiring additional hardware. The camera used is a Logitech C270 Webcam.

Motivation:

- Gain hands-on experience with embedded systems and real-time image processing.

- Learn to optimize performance on resource-constrained hardware.

- Learn how to decouple different threads/tasks to enhance performance and avoid bottle-necks.


<img width="2501" height="3222" alt="block_diagram" src="https://github.com/user-attachments/assets/e2e36478-3105-4189-9202-1e95fec16f2b" />



# Target Build System
We plan to use Yocto for this project.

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

V4L2 (Video4Linux2): For low-level webcam configuration.

Documentation: https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html

Yocto: For creating a minimal Linux system for the Raspberry Pi 4.

https://github.com/yoctoproject

# Previously Discussed Content
Planning to use yocto assignment from the 2nd course as a basis.

# New Content
New Content
Machine vision synchronome.

Techniques like threading, CPU-affinity, pre-emptive priority scheduling will be used.


Performance Optimization:

Decoupling the threads of frame acquisition, frame selection and frame writing to ensure optimized operation.


# Shared Material
We will reuse the Yocto configuration from previous assignments to set up the Raspberry Pi 4 environment.

# Open-Source Components Used

This project builds on the following open-source projects:

- [Yocto Project / Poky](https://www.yoctoproject.org/) — build system used to produce the custom Linux image for the Raspberry Pi 4.
- [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi) — Yocto BSP layer providing Raspberry Pi 4 board support.
- [meta-openembedded](https://github.com/openembedded/meta-openembedded) — collection of Yocto layers providing additional recipes and utilities.
- [BusyBox](https://busybox.net/) — minimal Unix userland included in the generated image.
- [Linux kernel](https://www.kernel.org/) — kernel running on the target, with the Raspberry Pi vendor patches applied via meta-raspberrypi.
- [V4L2 (Video4Linux2)](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html) — kernel API used by the synchronome application for webcam frame capture.
- [GCC](https://gcc.gnu.org/) and **[glibc](https://www.gnu.org/software/libc/)** — toolchain and C library used to build the application.
- [Docker](https://www.docker.com/) — used to provide a consistent Yocto build environment across host machines.

# Source Code Organization

Yocto will be hosted in this repo that we're in right now. 
https://github.com/cu-ecen-aeld/final-project-asabbagh4

rpi4 machine vision synchronize app will be hosted in a repository at
https://github.com/lt47/machine-vision-synchronome

## Team project members:
Abdul Rahman Alsabbagh: Contributor
Laye Tenumah: Contributor

# Schedule Page
[Project Schedule](https://github.com/users/asabbagh4/projects/2)