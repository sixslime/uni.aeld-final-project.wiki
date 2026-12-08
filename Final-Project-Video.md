# Project Video

This page provides a video demo of the project.

> Solo development: Ryan Taylor

# Video Demo

[Video Link](https://youtu.be/t_Btfd0OPsI)

The video demonstrates:
* Configuration format of keyd/remapper.
* Setup/connection of remapper device (USB keyboard -> device -> host computer).
* Basic remapping functionality (swap keys).
* "Overload" remapping function (X when held, Y when tapped).
* Hot-plug support (graceful handling of USB keyboard disconnect/reconnect).

## Challenges
My most difficult challenge when implementing this project were:
* Configuring Yocto/BitBake layers right, such that all software, kernel options, and USB device functionality worked together correctly.
* Debugging differences between QEMU and real onboard Raspberry Pi behavior (mostly finicky power-draw issues with certain keyboards).

## Lessons Learned
The most important topics I learned from this project were:
* More advanced Yocto configuration.
* The setup of a USB HID device.
* Basic Rust programming and interacting with `evdev` crate.
* Some familiarity with device protocols.


