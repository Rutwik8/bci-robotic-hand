# BCI-Controlled Robotic Hand

A brain-computer interface (BCI) that turns non-invasive EEG brain signals into finger movements of a 3D-printed robotic hand — built as an assistive/rehabilitation concept for stroke patients and people with motor impairments.

> Master of Engineering (Electronic Engineering) capstone project. Team project; I led the **hardware, actuation and control-firmware** side and its integration with the signal pipeline.

---

## Overview

A stroke or spinal injury can take away a person's control of a limb. This project explores restoring some of that function without using muscles or nerves at all: it reads the user's **EEG brain signals**, translates them into commands, and drives a **3D-printed robotic hand** to perform grips.

The full signal chain:

```
EEG headset  →  Signal acquisition (raw EEG)  →  Signal processing
(brain)          (OpenBCI / EEG device)          (filtering, feature
                                                  extraction, classification)
                                                        │
                                                        ▼
        Robotic hand  ◀──  Arduino control  ◀──  Movement command
        (servo-driven)       (firmware)           (e.g. grip / release)
```

Target grips included a **cylindrical grip, key pinch and tripod pinch** — the everyday hand functions that matter most for independence.

---

## My contribution

This was a team project; my focus was the physical system and its control:

- **Redesigned and 3D-printed the robotic hand** — fingers modelled as multi-segment linked chains with joints (MCP/DIP), driven to produce functional grips.
- **Built the electronics and actuation** — wired servo motors and the supporting electronics to an **Arduino** controller.
- **Wrote the control firmware** that drives the servos and translates incoming commands into coordinated finger movement.
- **Integrated the hardware with the EEG signal pipeline** so a classified brain signal results in a physical grip.
- **Bench-tested and debugged** the system to reliable operation, iterating on the mechanical and control design.

---

## How it works

1. **Acquisition** — non-invasive EEG is captured from the scalp (OpenBCI headset; NeuroSky MindWave and Emotiv EPOC were also evaluated during the project).
2. **Processing** — the raw EEG is band-pass filtered and processed (spatial filters, feature extraction across the standard Delta/Theta/Alpha/Beta/Gamma bands) and classified into a command, using OpenVibe and C++ (Qt).
3. **Command → motion** — the resulting command is sent to the Arduino, whose firmware drives the servo motors to move the fingers into the target grip.

---

## Hardware

- 3D-printed hand/glove (redesigned for reliability and a wearable form)
- Servo motors for finger actuation
- Arduino microcontroller
- EEG acquisition headset (OpenBCI)

## Software & signal processing

- EEG filtering & feature extraction: **OpenVibe**, **C++ (Qt)**
- Control firmware: **Arduino / embedded C**
- Frequency-band analysis (Delta, Theta, Alpha, Beta, Gamma)

---

## What I learned

The most useful lesson came from a setback: a **key component became unavailable mid-project**. Rather than stall, I went back to what the part needed to *do*, sourced an alternative that met those requirements, and **reworked the wiring, mechanical mounting and control firmware** around it — testing incrementally to confirm each change before moving on. It taught me to design with substitution in mind, understand a component by its function rather than its part number, and reduce risk by verifying in small steps.

---

## Tech & skills

`Embedded C` · `Arduino` · `Servo control` · `3D design & printing` · `EEG / BCI` · `Signal processing` · `OpenVibe` · `C++ (Qt)` · `Hardware bring-up & debugging`

---

## Status & next steps

Proof-of-concept delivered and demonstrated. Natural next steps: smoother multi-finger coordination, more robust real-time classification, and a cleaner wearable build.

---

## 📷 Media

_Add photos of the 3D-printed hand, the wiring/electronics, and a short demo clip here — they make this project land much harder with a reader._

<!-- ![Robotic hand](media/hand.jpg) -->
<!-- ![Electronics](media/wiring.jpg) -->
