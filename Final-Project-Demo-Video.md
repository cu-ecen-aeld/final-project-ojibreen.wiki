# Overview


This page contains an overview and demo of Omar's final project.

# Video Outline

The video demonstration: https://youtu.be/TgeyMAK0jlg

- Overview of what the device does.
- Hardware used.
- Demonstration of the client software interacting with the hardware device.

# Challenges

Some challenges implementing this project were:

- Setting up Buildroot to build for hardware. As I haven't done this before, it was a learning process and took some trial and error.
- Flashing image to hardware. I initially had some issues doing this using the dd command due to a driver issue. However, I was able to get passed this issue and flash images to the SD card multiple times throughout the project.
- Finding a good way to display the information in a way that didn't just involve streaming information to a console took some trial and error as well. I ended up finding an opensource library to help me display the information in a readable table that updates as new data is received.

# Lessons Learned

The most important topics I learned from this project were:

- How to implement a project on hardware.
- Information about boot loaders.
- Learning about software defined radio and how it can be used to create interesting applications.

