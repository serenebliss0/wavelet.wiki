# Getting Started

Welcome to Wavelet!

This guide walks you through setting up the Wavelet development environment from a completely fresh clone.

If this is your first time working with Wavelet, **follow this guide in order**. Some parts of the project depend on specific library configurations, so skipping setup steps can lead to confusing build errors later.

---

# 🧰 Prerequisites

Before starting, make sure you have the following installed.

## Required

### Git

Wavelet's source code is hosted in Git, so you'll need Git to clone and update the repository.

Check that Git is installed:

```bash
git --version
```

If this prints a version number, you're good.

---

### Visual Studio Code

Wavelet firmware development is primarily done using **Visual Studio Code**.

Install VS Code before continuing.

You'll also want the following VS Code extension:

- **PlatformIO IDE**

PlatformIO handles the firmware build system, dependency management, environments, and uploading firmware to the ESP32.

---

### PlatformIO

PlatformIO is required for building and flashing the Wavelet firmware.

After installing the PlatformIO extension, restart VS Code if necessary and verify that the PlatformIO interface appears in the sidebar.

You should be able to access:

**PlatformIO → Home**

---

# 📥 Clone the Repository

Open a terminal and clone the Wavelet repository:

```bash
git clone https://github.com/serenebliss0/wavelet.git
```

Then enter the project directory:

```bash
cd wavelet
```

Open the project in VS Code:

```bash
code .
```

> **Tip:** Open the root Wavelet directory in VS Code, not one of its subdirectories. PlatformIO needs to be able to find the project's `platformio.ini`.

---

# 📂 Understanding the Repository

Before building anything, it's useful to understand what you're looking at.

A simplified Wavelet repository looks something like:

#[addl(DIAG)]

The exact structure may change as the project develops.

The important thing is that Wavelet contains multiple components, rather than being a single firmware project.

If you're unsure where something belongs, check the **Project Structure** documentation.

---

# 📦 Firmware Dependencies

This is one of the most important parts of setting up Wavelet.

Wavelet uses a number of libraries for functionality such as:

- ESP32 hardware support
- Bluetooth Low Energy
- LVGL
- TFT displays
- QR-code generation
- Audio
- Networking
- Persistent storage

Some libraries are managed automatically by PlatformIO.

Others may require specific versions or configurations.

## ⚠️ Do not randomly replace libraries

Wavelet's firmware can depend on specific configurations of libraries such as **LVGL** and **TFT_eSPI**.

Installing a different version or adding a library through PlatformIO without understanding the existing configuration can cause:

- Compilation failures
- Missing symbols
- Display errors
- Conflicting definitions
- Incorrect pin configurations
- Completely broken UI builds

If the repository includes a bundled or configured version of a library, **use that version**.

See the **Dependencies** page for the complete list.

---

# 🎨 LVGL and TFT_eSPI

Wavelet's embedded graphical interface uses **LVGL** together with the display driver configuration.

This setup is particularly sensitive to configuration.

If you're using a fresh clone and encounter errors involving:

```text
lvgl
TFT_eSPI
TFT_eSPI.h
User_Setup
User_Setup_Select
```

**Do not immediately install another copy of the library.**

First check the **LVGL / TFT Setup Guide**.

Wavelet's configuration may differ from a standard PlatformIO installation.

---

# 🏗️ Building the Firmware

Once PlatformIO has loaded the project, select the appropriate environment for the device you're working with.

For example:

```text
Wavelet Regular
Wavelet Mini
```

The exact environment names are defined in `platformio.ini`.

You can build the selected environment using:

**PlatformIO → Build**

or from the terminal:

```bash
pio run -e <environment>
```

For example:

```bash
pio run -e regular
```

If the build succeeds, you'll see output similar to:

```text
========================= [SUCCESS] =========================
```

---

# 🔌 Connect Your Device

Connect the Wavelet device to your computer using USB.

Make sure:

- The USB cable supports **data**, not just charging.
- The ESP32 is powered.
- Your computer detects the device.
- No other program is currently using the serial port.

If PlatformIO cannot find the device, check the **Troubleshooting** page.

---

# Flashing Firmware

Once the device is connected, upload the firmware using:

**PlatformIO → Upload**

or:

```bash
pio run -e <environment> -t upload
```

PlatformIO will compile the firmware if necessary and then upload it to the connected ESP32.

After uploading, the device should reboot automatically.

---

# Serial Monitor

The serial monitor is one of the most useful tools when developing Wavelet firmware.

Open:

**PlatformIO → Monitor**

or run:

```bash
pio device monitor
```

You should see Wavelet's startup messages.

```text
[WAVELET] First boot — entering BLE setup mode
[BLE] Advertising as WVL-regular
```

These messages are useful for determining what the device is currently doing.

When debugging Wavelet, **always check the serial output before assuming the hardware is broken.**

---

# 📱 Setting Up the Companion App

Wavelet also includes a Flutter companion application.

If you're working on the app, you'll additionally need:

- Flutter SDK
- Dart
- Android Studio and/or the appropriate mobile development tooling
- A supported Android/iOS development environment
- Firebase configuration

Navigate to the application directory and install the Flutter dependencies:

```bash
flutter pub get
```

Then verify the Flutter installation:

```bash
flutter doctor
```

Resolve any required issues reported by `flutter doctor` before continuing.

For the complete application setup, see:

**[Companion App Setup]**

---

# Firebase

The Wavelet Companion application uses Firebase for services including authentication and cloud data.

A local development environment therefore needs the appropriate Firebase configuration.

Do **not** commit private credentials, secrets, API keys intended to remain private, or local configuration files containing sensitive information.

If you're setting up Firebase for the first time, follow:

**[Firebase Setup]**

---

# 📡 Connecting to a Wavelet Device

Once the firmware is flashed and the companion application is running, you can begin the device setup process.

The exact process depends on the device.

## Wavelet Regular

Regular enters its BLE setup mode when required.

The device advertises itself so that the companion application can discover and connect to it.

A typical flow is:

```text
Power on
   │
   ▼
Device initialization
   │
   ▼
BLE setup mode
   │
   ▼
Advertising
   │
   ▼
Companion discovers device
   │
   ▼
Companion connects
   │
   ▼
Device configuration
```

## Wavelet Mini

Mini uses an additional provisioning flow involving a QR code.

The QR code contains information that allows the companion application to identify and configure the device.

The exact protocol is documented in:

**[BLE Protocol]**

and

**[Device Provisioning]**

---

# First Development Build

If everything has been configured correctly, your first development cycle should look roughly like this:

```text
Clone repository
       │
       ▼
Install VS Code + PlatformIO
       │
       ▼
Install project dependencies
       │
       ▼
Connect ESP32
       │
       ▼
Select environment
       │
       ▼
Build firmware
       │
       ▼
Flash firmware
       │
       ▼
Open Serial Monitor
       │
       ▼
Test device
       │
       ▼
Start developing 🌊
```

---

# Something Went Wrong?

Don't panic.

Before changing random dependencies, check the troubleshooting documentation.

### Build errors

Check:

**[Build Troubleshooting]**

### LVGL / display errors

Check:

**[LVGL & TFT Troubleshooting]**

### BLE problems

Check:

**[BLE Troubleshooting]**

### Flutter problems

Check:

**[Companion App Troubleshooting]**

### ESP32 crashes

Check:

**[ESP32 Debugging]**

---

# ❗ Important Development Rules

A few things will save you a *lot* of pain.

### 1. Don't blindly update dependencies

A newer library isn't automatically a compatible library.

If Wavelet works with a particular version, there's usually a reason.

### 2. Don't commit generated or local configuration accidentally

Check `.gitignore` before committing.

Especially when working with:

- Firebase
- PlatformIO
- Flutter
- IDE configuration
- Local secrets

### 3. Check the serial monitor

If the firmware builds but behaves strangely, serial output is usually the first place to look.

### 4. Read the existing configuration before changing it

Wavelet's firmware contains several pieces that depend on one another.

Changing one configuration file can have consequences somewhere completely different.

### 5. Document unusual fixes

If you spend two hours discovering that a bizarre error is caused by a very specific configuration issue, **write it down.**

The next developer shouldn't have to spend those same two hours.

---

# 🌊 You're Ready

If you've made it this far, you should now have:

- ✅ The Wavelet repository
- ✅ VS Code
- ✅ PlatformIO
- ✅ The required firmware dependencies
- ✅ A configured development environment
- ✅ A connected ESP32
- ✅ Successfully compiled firmware
- ✅ Successfully flashed firmware
- ✅ Access to the serial monitor
- ✅ The tools needed to begin development

From here, choose what you want to work on:

**→ [Wavelet Architecture]**  
Understand how the entire ecosystem fits together.

**→ [Firmware]**  
Dive into the ESP32 codebase.

**→ [Companion App]**  
Work on the Flutter application.

**→ [BLE Protocol]**  
Understand how Wavelet devices communicate.

**→ [Hardware]**  
Learn how the physical devices are assembled.

**→ [Contributing]**  
Start making changes and submitting pull requests.

---

# One Last Thing

Wavelet is a project under active development.

That means this documentation will evolve alongside the project.

Welcome to Wavelet.
