# Overview

## Objectives

This primary objective of this project is to create device that remaps USB keyboard input based on user-configuration and sends the remapped keyboard input through USB output. When this device is plugged into a host computer and USB keyboard, the host should recieve remapped key-presses as regular USB keyboard input--no dependency on the host computer's OS/software/configuration.

### Checklist

- [x] Implement primary functionality.
- [ ] Forward LED/other signals (e.g. capslock LED signal) from the host computer to the input keyboard(s).
- [ ] Pull remapping configuration from pre-set git remote repository when connected to the internet (via ethernet).
- [ ] Custom configuration schema instead of keyd config schema (would allow for more convenient control over device behavior).
- [ ] Toggleable "passthrough mode" where remapping is bypassed.

## Motivation

I exclusively use a custom keyboard layout (based on dvorak) on my home computer. Whenever I use a computer anywhere else, I either switch the computer's configured keyboard layout to dvorak (which is suboptimal and often a hassle) or type embarrassingly slow while looking at the keyboard. I have always thought to myself, "it would be great to have a keyboard pre-configured with my layout so that I could use it on any computer." (I ignore nonsense thoughts like "I should learn how to type effectively on a standard QWERTY layout.") This class gave me the perfect excuse and resources to actually make that happen.

## Project Description

A **Raspberry Pi 4B** USB "middleman" device between USB keyboard(s) and a host computer, remapping keyboard input in hardware, so the host needs no software or drivers. The Pi runs a custom **Yocto** Linux image where **keyd** (open-source program) intercepts and remaps input from any number of hot-pluggable keyboards. **remapper-bridge** (Rust program I wrote) then grabs keyd's virtual keyboard, converts Linux keycodes into USB HID reports, and writes them to a configfs HID gadget. To the host, the Pi's USB-C port shows up as an ordinary USB keyboard.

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
     |  - EVIOCGRAB keyd's virtual kbd (via evdev)      |
     |  - Linux keycodes & events -> HID report format: |
     |     [mods][00][k1][k2][k3][k4][k5][k6]           |
     |  - write HID report to HID device                |
     +-------------------------+------------------------+
                               |  write() /dev/hidg0
-------------------------------|-----------------------------------------------------
 KERNEL                        v
     f_hid function  <-- configfs gadget "remapper" (libcomposite)
          |                  created by usb-gadget-keyboard.service
          v
     dwc2 UDC  fe980000.usb   (dtoverlay=dwc2,dr_mode=peripheral config)
          |
==========|==========================================================================
          v  USB-C (data & power)
  +--------------------+
  |   Host computer    |   sees "Remapper Keyboard" (1d6b:0104)
  |  stock HID driver  |   as a plain boot-protocol keyboard
  +--------------------+

 SYSTEMD BOOT ORDER:
   usb-gadget-keyboard ──> keyd ──> remapper-bridge
   (makes /dev/hidg0)               (needs hidg0, waits for keyd's virtual kbd)

 DEBUG PATHS INCLUDED:
   No-bridge mode ("KEYD_VKBD=usb-gadget" config opt.): 
    keyd -> /dev/hidg0
   QEMU mode:
    QEMU usb-kbd -> keyd -> bridge -> hidg0 -> dummy_hcd -> loops back into the guest as 1d6b:0104
        (keyd's config excludes that device so it can't feed back into itself)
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

- Creating [systemd](https://systemd.io/) services.
- Creating a USB HID boot-keyboard gadget (`/dev/hidg0`).
- Using the Rust programming language.

## Shared Material
*(N/A)*

## Source Code Organization

- [Application (remapper-bridge) repository](https://github.com/sixslime/uni.aeld-final-project.program)
- [Yocto repository](https://github.com/sixslime/uni.aeld-final-project.yocto)

## Team project members:

[Ryan Taylor](https://github.com/sixslime)

## Schedule Page
TODO

## Design Decisions

### Why Make a Bridge Program if Keyd Can Already Write Directly to HID?
The bridge program affords me more customizable device behavior in the future, even though it is not demonstrated in the current state of the project. It also avoids a bug in keyd, where EAGAIN signals are ignored when writing asynchronously to a HID device, leading to dropped inputs on particularly slow HID devices (such as when using `dummy_hcd` on QEMU).

### Why Use Rust?
I would like to have a future career in Rust development rather than C, and I thought this would be a good learning opportunity. Rust seemed like a reasonable choice given the scope and application of this project.