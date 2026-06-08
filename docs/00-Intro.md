# Basic Techniques for Android Application Manipulation

## Binary Patching

Modifying application binaries by:

* Editing binary files using a hex editor
* Decompiling the application
* Modifying the decompiled code
* Reassembling and rebuilding the application

## Code Injection

Allows exploration and modification of processes at runtime.

### Common Frameworks

* **Frida** – Android
* **ElleKit** – iOS
* **Xposed** – Android

---

# Obfuscation

The goal of obfuscation is to discourage reverse engineers from performing further analysis and make reverse engineering efforts less worthwhile.

## Common Obfuscation Techniques

* Name Obfuscation
* Instruction Substitution
* Control Flow Flattening
* Dead Code Injection
* String Encryption
* Packing

---

# Binary Analysis

For native binaries, **Dynamic Binary Instrumentation (DBI)** frameworks provide powerful runtime analysis capabilities.

They allow recording and analyzing program execution instruction by instruction.

## Examples

* Valgrind
* Intel PIN

---

# Emulator-Based Analysis

## Emulator

Emulates both hardware and software components.

Characteristics:

* Simulates RAM, CPU, battery behavior, and system calls
* Provides an environment similar to a real device

### Example

* QEMU (Android)

## Simulator

Simulates only the software environment.

Characteristics:

* Does not include the actual kernel or hardware components
* Real device applications may not execute correctly or exhibit authentic behavior

### Example

* iOS Simulator (Xcode)

> The only available iOS emulator is provided as a commercial SaaS solution.
