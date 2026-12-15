# 💻 TryHackMe: Operating Systems

**Status:** ✅ Completed **Platform:** TryHackMe **Category:** Operating System Fundamentals

## Overview

This room covers the core architecture of an operating system: how it coordinates hardware, software, and users, enforces privilege boundaries, and enables system interaction through graphical and command-line interfaces.

## What I Learned

### Core Architecture & Privilege Separation
* How an Operating System acts as the central coordinator between physical hardware, applications, and users
* The difference between **Kernel Space** (privileged core with direct hardware access) and **User Space** (restricted environment where regular applications run)
* How applications use **system calls** to safely request hardware actions from the kernel without compromising system stability or security

### Operating System Duties
* **Process Management:** Scheduling and prioritizing CPU time across running applications
* **Memory Management:** Allocating and isolating RAM per process, and using virtual memory when RAM runs low
* **File System Management:** Organizing directories, paths, permissions, and file metadata
* **User Management:** Handling user accounts, authentication, and data separation
* **Device Management:** Loading drivers and providing a Hardware Abstraction Layer (HAL) for peripherals

### Built-in OS Security
* **Authentication:** Verifying user identity via passwords and biometrics
* **Permissions:** Controlling read, write, and execute access to files and resources
* **Isolation:** Keeping processes contained in protected memory boundaries
* **System Protection:** Safeguarding critical OS files and configurations from unauthorized changes

### Interfaces & OS Landscape
* **GUI vs. CLI:** Graphical interfaces offer intuitive visual navigation, while the command line provides speed, precision, scripting, and control over headless servers
* **OS Categories:** How operating systems are tailored across **Desktop** (Windows, macOS, Ubuntu), **Server** (Ubuntu Server, RHEL, Windows Server), **Mobile** (Android, iOS), **Embedded/IoT** (OpenWrt, FreeRTOS), and **Virtual/Cloud** (Amazon Linux, Alpine Linux) environments

### Hands-On Investigation 1
* Navigated an **Ubuntu Linux** desktop lab environment
* Checked OS version and release information via system settings (`About This Computer`) and explored the `Home` directory structure

### Hands-On Investigation 2
* Navigated an **Ubuntu Linux** environment and checked OS release details via system settings (`About This Computer`)
* Enumerated `/home` using `ls /home` and `ls -a /home` to identify standard and hidden user directories instead of guessing paths blindly
* Corroborated the GUI directory count from the terminal using `ls -1 /home | wc -l` for a fast, reproducible check
