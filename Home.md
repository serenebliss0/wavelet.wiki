# Wavelet Wiki

Welcome to the **Wavelet Wiki** — the central hub for understanding, building, developing, and contributing to Wavelet.

Wavelet is a family of smart speakers built around **ESP32 hardware**, with custom firmware, a companion mobile application, and a shared ecosystem designed to make setting up and controlling the devices as painless as possible.

This wiki documents everything from **setting up a development environment** to understanding Wavelet's internal architecture, communication protocols, hardware, and software.

Whether you're here because you want to build Wavelet, contribute to the project, understand how it works, or simply figure out why something exploded during compilation you're in the right place.

---

## Getting Started

New to Wavelet?

Start here.

**[Getting Started](get_started.md)**

Set up everything you need to build and run Wavelet from scratch.

You'll find:

- Required software and tools
- Repository setup
- Dependency installation
- PlatformIO configuration
- Flutter application setup
- Firebase configuration
- Building and flashing firmware
- Initial device setup

> **First time working on Wavelet? Start here before touching anything else.**

---

## The Wavelet Ecosystem

Wavelet isn't just one program.

It is an ecosystem made up of several components that work together.

### Wavelet Regular

The standard Wavelet speaker.

Wavelet Regular is an **ESP32-based Bluetooth speaker** designed to operate as a standalone audio device while communicating with the Wavelet ecosystem for configuration and control.

**[Learn about Wavelet Regular →]**

### Wavelet Mini

A smaller Wavelet device with additional provisioning capabilities.

Unlike Regular, Mini uses a QR-based setup flow to simplify device onboarding.

**[Learn about Wavelet Mini →]**

### 📱 Wavelet Companion

The mobile application used to configure and interact with Wavelet devices.

The application is built with **Flutter** and uses Firebase for authentication and cloud data.

**[Learn about the Companion App →]**

### ☁️ Wavelet Backend

Wavelet's cloud infrastructure handles things such as authentication, user data, and device-related information.

**[Learn about the Backend →]**

---

## 🏗️ How It Fits Together

At a high level, the Wavelet ecosystem looks something like this:

#[addl(DIAG)]

The exact communication paths depend on the device and operation, but the general idea is simple:

**Hardware runs the firmware.  
The app configures and controls the hardware.  
The backend provides the services that connect the ecosystem together.**

---

# Project Structure

Wavelet contains several layers of software and hardware.

Understanding the repository structure makes navigating the project considerably easier.

### Firmware

The embedded software running on Wavelet devices.

This includes:

- Device initialization
- Audio functionality
- Bluetooth/BLE communication
- Wi-Fi configuration
- Display interfaces
- LVGL user interfaces
- Persistent storage
- Device provisioning

**[Explore the Firmware →]**

### Companion App

The Flutter application responsible for interacting with Wavelet devices.

This includes:

- Authentication
- Device discovery
- BLE communication
- Device setup
- QR provisioning
- User/device management

**[Explore the Companion App →]**

### Hardware

Documentation for the physical devices.

This section covers:

- ESP32 boards
- Displays
- Audio hardware
- Wiring
- Components
- Pin assignments
- Hardware revisions

**[Explore the Hardware →]**

---

# Communication

Wavelet devices communicate with the companion application primarily through **Bluetooth Low Energy (BLE)** during provisioning and device interaction.

The BLE protocol is documented so that developers can understand exactly how the app and firmware communicate.

You'll find documentation for:

- Services
- Characteristics
- UUIDs
- Read/write operations
- Notifications
- Device information
- Wi-Fi provisioning
- Setup tokens
- Connection states

**[Explore the BLE Protocol →]**

> If you're modifying BLE behaviour, **read the protocol documentation first**.  

---

# User Interface

Wavelet's embedded interfaces are built using **LVGL**.

The UI development workflow involves **EEZ Studio**, LVGL, and the display hardware.

This section explains:

- LVGL configuration
- EEZ Studio projects
- Generated UI code
- TFT configuration
- Display initialization
- Screens and navigation
- Adding new UI elements
- Common LVGL build issues

**[Explore UI Development →]**

---

# Development

Wavelet is an actively developed project, so things will occasionally break.

Usually spectacularly.

The development section contains information for people working directly on the codebase.

### Building

Learn how to compile each Wavelet environment and produce firmware binaries.

**[Build Wavelet →]**

### Flashing

Learn how to upload firmware to supported ESP32 devices.

**[Flash Firmware →]**

### Debugging

Learn how to interpret serial output, crashes, backtraces, Guru Meditation errors, and other embedded disasters.

**[Debugging Guide →]**

### Dependencies

Wavelet depends on several libraries and tools whose versions and configuration can matter.

This section documents the expected dependencies and configurations used by the project.

**[Dependency Guide →]**

---

# 🐛 Troubleshooting

Something doesn't work?

Before sacrificing your ESP32 to the silicon gods, check the troubleshooting guide.

Common problems include:

- PlatformIO build failures
- Missing libraries
- TFT_eSPI configuration problems
- LVGL compilation errors
- BLE connection failures
- Flutter BLE issues
- Firebase permission errors
- Device provisioning failures
- Display initialization problems
- ESP32 Guru Meditation errors
- Unexpected boot behaviour

**[Open Troubleshooting →]**

If you've encountered a problem that isn't documented, consider creating an issue.

---

# Contributing

Wavelet is built to be developed collaboratively.

If you want to contribute, you can help with:

- Firmware
- Flutter development
- UI/UX
- Hardware
- Documentation
- Testing
- Bug fixes
- New features

Before opening a pull request, check the contribution guidelines to understand the project's development workflow and conventions.

**[Contribution Guide →]**

Even small improvements are useful.

---

# Documentation Philosophy

The Wavelet Wiki isn't intended to be a giant collection of technical information that nobody reads.

The goal is to make Wavelet **understandable**.

Documentation should answer three questions:

### What is this?

Explain the component, system, or concept.

### How does it work?

Explain the important implementation details and how the pieces interact.

### How do I use or modify it?

Give practical instructions that someone can actually follow.

When possible, documentation should explain **why** something is configured a certain way rather than simply saying:

> "Don't change this."

If a configuration is important, explain why it exists.

If a dependency is required, explain what depends on it.

If something looks weird, explain why it's weird.

---

# 🗺️ Where Should I Go?

Not sure where to start?

| You want to... | Start here |
|---|---|
| Set up Wavelet for the first time | **Getting Started** |
| Understand the architecture | **Architecture** |
| Work on ESP32 firmware | **Firmware** |
| Work on the Flutter app | **Companion App** |
| Understand BLE | **BLE Protocol** |
| Modify the embedded UI | **UI / LVGL** |
| Build the project | **Build Guide** |
| Fix an error | **Troubleshooting** |
| Work on hardware | **Hardware** |
| Contribute code | **Contributing** |
| See what's changed | **Releases / Changelog** |

---

# 🌊 The Wavelet Philosophy

Wavelet is an ongoing project.

Things will change.

Hardware will be revised.  
APIs will evolve.  
BLE characteristics will be added.  
Screens will be redesigned.  
Libraries will break for absolutely no reason.  
Someone will inevitably forget to update the documentation.

That's okay.

This wiki exists to make those changes easier to understand and easier to build upon.

**Build something. Break something. Fix something. Document it.**

And if you find yourself staring at a compiler error at 3 AM wondering why an ESP32 speaker needs twelve layers of abstraction to play music...

Welcome to Wavelet. 🎀

---

## 🌊 Happy hacking.

**Wavelet Wiki**  
*Documentation for the Wavelet ecosystem.*