# Overview

## Objective

This objective of this project is to create device that remaps USB keyboard input based on user-configuration and sends the remapped keyboard input through USB output, acting as a "middleman" device between a keyboard and a computer. When this device is plugged into a host machine, the host should recieve the device output (remapped input of they keyboard) as regular USB keyboard input--no dependency on the host machine's OS/software/configuration of the host machine.

### Strech Objectives
- [ ] Forward LED/other signals (e.g. capslock LED signal) from the host machine to the input keyboard(s).
- [ ] Pull remapping configuration from pre-set git remote repository when connected to the internet (via ethernet).
- [ ] Custom configuration schema instead of keyd config schema (would allow for more control over device behavior).
  - [ ] Have a togglable "passthrough mode", where remapping is bypassed until toggled off.

## Motivation

I have exclusively used a custom keyboard layout (based on dvorak) on my home computer for years. This is great when I'm at home, but whenever I have to use a computer *anywhere* else, I either have to switch the computer's configured keyboard layout to dvorak (which is not always feasable, and when it is, it's a hassle) or type embarrassingly slow while looking at the keyboard; neither of these cases are ideal, and it makes me dread using anyone else's computer. I have always thought to myself, "it would be so cool to have a keyboard pre-configured with my layout so that I could use on any computer." Nonsense such as "I should learn how to type effectively on a standard QWERTY layout." has never crossed my mind.

I have had the idea for this device since I started dabbling in custom keyboard layouts (~3 years ago), but this class gave me the perfect excuse and resources to actually make it happen.

## Project Description

A **Raspberry Pi 4** USB "middleman" device between USB keyboard(s) and a host computer, remapping keyboard input in hardware, so the host needs no software or drivers. The Pi runs a custom **Yocto** Linux image where **keyd** (open-source program) intercepts and remaps input from any number of hot-pluggable keyboards. **remapper-bridge** (Rust program I wrote) then grabs keyd's virtual keyboard, converts Linux keycodes into USB HID reports, and writes them to a configfs HID gadget. To the host, the Pi's USB-C port shows up as an ordinary USB keyboard.

## System Architecture Diagram

```
  +----------------+
  |  USB keyboard  |
  +-------+--------+
          |  USB HID
==========|========================================== Raspberry Pi 4B (remapper-image) ==
          v
     [ USB-A port, host mode ]
          |
 KERNEL   v
     usbhid -> input core -> /dev/input/eventX
          |
----------|--------------------------------------------------------------------------
 USER     v
     +--------------------------------------------------+
     | keyd                               keyd.service  |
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
     | remapper-bridge (Rust)    remapper-bridge.service|
     |  - EVIOCGRAB keyd's virtual kbd (evdev crate)    |
     |  - Linux keycode -> HID usage ID                 |
     |  - track modifiers + held keys                   |
     |  - write 8-byte boot report:                     |
     |    [mods][00][k1][k2][k3][k4][k5][k6]            |
     +-------------------------+------------------------+
                               |  write() /dev/hidg0
-------------------------------|-----------------------------------------------------
 KERNEL                        v
     f_hid function  <-- configfs gadget "remapper" (libcomposite)
          |                  created by usb-gadget-keyboard.service
          v
     dwc2 UDC  fe980000.usb   (dtoverlay=dwc2,dr_mode=peripheral)
          |
==========|==========================================================================
          v  USB-C, device mode (carries data and power)
  +--------------------+
  |   Host computer    |   enumerates "Remapper Keyboard" (1d6b:0104)
  |  stock HID driver  |   as a plain boot-protocol keyboard
  +--------------------+


 systemd boot order:
   usb-gadget-keyboard ──> keyd ──> remapper-bridge
   (makes /dev/hidg0)               (needs hidg0, waits for keyd's virtual kbd)

 debugging paths included:
   No-bridge mode:  keyd --(KEYD_VKBD=usb-gadget)--> /dev/hidg0 directly
   QEMU mode:       QEMU usb-kbd -> keyd -> bridge -> hidg0 -> dummy_hcd
                    -> loops back into the guest as 1d6b:0104
                    (keyd's config excludes that device so it can't feed back into itself)
```

## Target Build System

This project uses Yocto 6.0 (wynrose).

## Hardware Platform

This project uses Raspberry Pi 4 as the hardware platform. [meta-raspberrypi](https://git.yoctoproject.org/meta-raspberrypi/about/) enables support for this platform with Yocto.

For this project specifically, the following yocto configuration for meta-raspberrypi is set:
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
TBD: Modify the content below:

- [Application (remapper-bridge) repository](https://github.com/sixslime/uni.aeld-final-project.program)
- [Yocto repository](https://github.com/sixslime/uni.aeld-final-project.yocto)

## Team project members:

[Ryan Taylor](https://github.com/sixslime)

# Schedule Page
TBD: Include link to shared schedule wiki page below.