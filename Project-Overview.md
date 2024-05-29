# Overview

The goal of this project will be to apply the Buildroot and Linux systems knowledge gained throughout the semester. The work done on this final project will attempt to implement an ADS-B (Automatic Dependent Surveillance Broadcast) receiver using Linux and SDR (Software Defined Radio) technology. This project will have two major components:

1. A Linux-powered hardware device with a connected antenna for receiving ADS-B signals from passing aircraft, as well as the required open-source software for streaming the raw ADS-B signals over TCP.
2. A client program capable of connecting to the hardware device over TCP to decode raw ADS-B signals and display meaningful information to the user, such as aircraft callsign, altitude, heading, and velocity.

The following block diagram depicts the setup:

![image](https://github.com/cu-ecen-aeld/final-project-ojibreen/assets/9868660/699d5321-ff17-4f25-aff4-823acf03ce56)

# Target Build System

Buildroot

# Hardware Platform

This project will ultimately target a Raspberry Pi 4 64-bit hardware device and RTL-SDR USB dongle with connected antenna for receiving ADS-B signals. This board is supported by Buildroot, and is one of the recommended hardware platforms for this course. For initial development, QEMU emulation will be used in much the same way it was used throughout the course but modified to support required USB and RTL-SDR drivers. The Buildroot configuration will require additional packages to support both the hardware and emulated targets, including librtlsdr, libusb, and dump1090. Moreover, the QEMU target will require USB passthrough from the host to access a connected RTL-SDR device.

# Open Source Projects Used

- librtlsdr: The required C library to access and process signals received from the RTL-SDR device. This library is also required by dump1090.
- dump1090: An open-source program for connecting to an RTL-SDR device and streaming raw signals over TCP.
- pyModeS: A Python library used to decode raw ADS-B signals.
- Rich: A Python library that will be used to display decoded ADS-B information in a dynamically updated table display.

# Previously Discussed Content

No previous assignment content will be used outside of the Buildroot and QEMU skills gained in the course.

# New Content

A Python-based client program for connecting to a running TCP server hosted on the hardware device will be used as new content not previously discussed in the course.

# Shared Material

Components from previous semesters will not be used, but the Buildroot repository structure used in previous assignments will be used as a basis for this project.

# Source Code Organization

Buildroot repository will be hosted at [https://github.com/cu-ecen-aeld/final-project-ojibreen](https://github.com/cu-ecen-aeld/final-project-ojibreen)

ApplicationX code will be hosted at [https://github.com/cu-ecen-aeld/assignments-3-and-later-ojibreen](https://github.com/cu-ecen-aeld/assignments-3-and-later-ojibreen)

# Team Members

I will be taking on this project on my own and will be the primary developer.

# Schedule Page

[Final Project Assignment Schedule](https://github.com/cu-ecen-aeld/final-project-ojibreen/wiki/Final-Project-Assignment-Schedule)

