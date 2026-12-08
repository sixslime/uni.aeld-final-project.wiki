# Overview

## Objective

The primary objective of this project is to create a device that remaps USB keyboard input based on user-configuration and sends the remapped keyboard input through USB output. When this device is plugged into a host computer and USB keyboard, the host should recieve remapped key-presses as regular USB keyboard input--no dependency on the host computer's OS/software/configuration.

### Stretch Goals

- [ ] Forward LED/other signals (e.g. capslock LED signal) from the host computer to the input keyboard(s).
- [ ] Pull remapping configuration from pre-set git remote repository when connected to the internet and/or via configurable keypress.
- [ ] Custom configuration schema instead of keyd config.
- [ ] Toggleable "passthrough mode" where remapping is bypassed.
- [ ] N key rollover (more than 6).

## Motivation

I exclusively use a custom keyboard layout (based on dvorak) on my home computers. Whenever I use any other computer, I either switch the computer's configured keyboard layout to dvorak (which is suboptimal and a hassle) or type embarrassingly slow while looking at the keyboard. I have always thought it would be cool to have a keyboard pre-configured with my layout, so that I could use it on any computer. This class gave me the perfect excuse and resources to actually make that happen. *No, I have never thought it would be cool to re-learn how to type effectively on a standard QWERTY layout.*

## Project Description

A custom **Yocto** Linux image intended for a **Raspberry Pi 4B** where **keyd** (open-source program) intercepts and remaps input from any number of hot-pluggable keyboards. **remapper-bridge** (Rust program I wrote) then grabs keyd's output virtual keyboard, converts Linux keycodes into USB HID reports, and writes them to a configfs HID gadget such that the Pi's USB-C port shows up as an ordinary USB keyboard when connected to a host computer.

## System Architecture Diagram

```
  +----------------+
  |  USB keyboard  |
  +-------+--------+
          |  USB HID
==========|========================================== Raspberry Pi 4B ===============
          v
     [ USB-A port ]
          |
 KERNEL   v
     usbhid -> input core -> /dev/input/eventX
          |
----------|--------------------------------------------------------------------------
 USER     v
     +--------------------------------------------------+
     | (keyd)                             keyd.service  |
     |  - EVIOCGRAB the physical keyboard               |
     |  - apply /etc/keyd/default.conf                  |
     |  - emit remapped events via uinput               |
     +-------------------------+------------------------+
                               |  /dev/uinput
-------------------------------|-----------------------------------------------------
 KERNEL                        v
     uinput -> "keyd virtual keyboard" (0fac:0ade) -> /dev/input/eventY
                               |
-------------------------------|-----------------------------------------------------
 USER                          v
     +--------------------------------------------------+
     | (remapper-bridge)        remapper-bridge.service |
     |  - EVIOCGRAB keyd's virt. keyboard (via evdev)   |
     |  - Linux keycodes -> HID report format:          |
     |  [ modbits | 0x0 | K1 | K2 | K3 | K4 | K5 | K6 ] |
     |  - write HID report to HID device                |
     +-------------------------+------------------------+
                               |  write() /dev/hidg0
-------------------------------|-----------------------------------------------------
 KERNEL                        v
     f_hid function  <-- configfs gadget "remapper" (libcomposite)
          |              (created by usb-gadget-keyboard.service)
          v
     dwc2 UDC fe980000.usb  (dtoverlay=dwc2,dr_mode=peripheral config)
          | 
==========|==========================================================================
          v  USB-C (data out, power in)
  +--------------------+
  |   Host computer    |   sees "Remapper Keyboard" (1d6b:0104)
  |  stock HID driver  |   as a plain boot-protocol keyboard
  +--------------------+

 SYSTEMD SERVICE ORDER:
   usb-gadget-keyboard => keyd => remapper-bridge
   (makes /dev/hidg0)             (needs hidg0, waits for keyd's virtual keyboard)

 DEBUG PATHS INCLUDED:
   No-bridge ("KEYD_VKBD=usb-gadget" config opt.): 
    keyd -> /dev/hidg0
   QEMU:
    QEMU usb-kbd -> ... -> hidg0 -> dummy_hcd -> loops back into the guest as 1d6b:0104
        (keyd config excludes 1d6b:0104 so it can't feed back into itself)
```

## Target Build System

This project uses Yocto 6.0 (wynrose).

## Hardware Platform

This project uses **Raspberry Pi 4B** as the hardware platform. [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi/about/) enables support for this platform with Yocto.

The following Yocto configuration for meta-raspberrypi is required:
```
# config.txt: dtoverlay=dwc2,dr_mode=peripheral (USB-C becomes a device)
ENABLE_DWC2_PERIPHERAL = "1"   
```

## Open Source Projects Used

- [keyd](https://github.com/rvaiya/keyd) - Used as the primary remapping engine/logic. Already provides a very powerful and robust configuration system.
- [Rust toolchain](https://rust-lang.org/) - The bridge program is written in Rust.
- [`evdev`](https://crates.io/crates/evdev) (and its dependencies) - A Rust re-implementation of the C [`libevdev`](https://wiki.freedesktop.org/Software/libevdev/) library. Used in the bridge program to grab and interact with keyd's virtual keyboard.

## Previously Discussed Content

- Creating and configuring Yocto projects / BitBake recipes.
- Making init/setup bash scripts.
- General Linux kernel concepts.

## New Content

- More advanced Yocto configuration.
- Creating [systemd](https://systemd.io/) services.
- Creating a USB HID boot-keyboard gadget (`/dev/hidg0`).
- Using the Rust programming language.

## Shared Material
*(N/A)*

## Source Code Organization

- [Yocto Repository (remapper-image)](https://github.com/sixslime/uni.aeld-final-project.yocto)
- [Application Repository (remapper-bridge)](https://github.com/sixslime/uni.aeld-final-project.program)

## Team project members:

[Ryan Taylor](https://github.com/sixslime)

## Schedule Page

[Schedule Page](https://github.com/users/sixslime/projects/8/views/1)

## Design Q&A

### Why make a bridge program if keyd can already write directly to USB HID?
The bridge program affords me more customizable device behavior in the future, even though it is not demonstrated in the current state of the project. It also avoids a bug in keyd in which the EAGAIN code is ignored when making non-blocking writes to a HID device, leading to dropped inputs on particularly slow HID devices (e.g. `dummy_hcd` on QEMU).

### Why use Rust?
I would like to have a career in Rust rather than C development, and I figured this would be a good learning opportunity. Rust seemed like a reasonable choice given the scope and application of this project.