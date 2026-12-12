# Sign2Speech – Your Signs, Our Voice

An Embedded Sign Language Recognition System using ESP32-CAM and ESP32 with OLED Display.

## 1. Project Overview

Sign2Speech is an embedded system developed to recognize hand gestures and convert them into readable characters.

The system uses an ESP32-CAM module to capture hand gestures and perform sign recognition. The recognized character is transmitted to a second ESP32 development board, which displays the corresponding letter on an OLED display.

The main objective is to support communication accessibility through an affordable embedded hardware solution.

## 2. Objectives

- Capture hand gestures using ESP32-CAM.
- Recognize hand signs and identify corresponding letters.
- Transfer recognized character data between two ESP32 boards.
- Display the recognized letter on an OLED display.
- Develop a compact and low-cost sign recognition prototype.

## 3. Hardware Components

| Component | Function |
|---|---|
| ESP32-CAM | Captures hand gesture images |
| Camera Module | Captures visual input |
| ESP32 Development Board | Receives and processes character data |
| OLED Display | Displays recognized letters |
| Connecting Wires | Hardware interconnections |
| Power Supply | Powers the prototype |

## 4. Software and Technologies

- Embedded C/C++
- Arduino IDE
- ESP32 Platform
- Image Capture and Sign Recognition
- Inter-board Communication
- OLED Display Interface

## 5. System Architecture

The project consists of two main processing units.

**Unit 1 – Sign Recognition**

The ESP32-CAM captures hand gestures through its camera and identifies the corresponding character.

**Unit 2 – Character Display**

The second ESP32 receives the recognized character and displays it on the OLED screen.

## 6. Working Principle

1. The camera captures the user's hand gesture.
2. The ESP32-CAM processes the captured input.
3. The corresponding alphabet is recognized.
4. The recognized character is transmitted to the second ESP32.
5. The second ESP32 receives the character.
6. The OLED display displays the recognized letter.

## 7. Hardware Connection

The prototype uses two ESP32 boards:

- ESP32-CAM with camera module for gesture recognition.
- ESP32 development board connected to an I2C OLED display for character output.

The exact communication protocol and GPIO assignments should be documented according to the final hardware connections and source code.

## 8. Circuit Diagram

![Sign2Speech Circuit Diagram](Circuit_Diagram/Sign2Speech_Circuit.png)

## 9. Prototype Images

Add photographs of the actual working hardware prototype here.

![Sign2Speech Hardware Prototype](Hardware_Images/Sign2Speech_Prototype.jpg)

## 10. Output

The recognized alphabet is displayed on the OLED display connected to the second ESP32 board.

Add actual recognition output screenshots and photographs in the Output_Images folder.

## 11. Applications

- Communication assistance
- Sign language learning
- Accessibility technology
- Human-computer interaction
- Educational assistive systems

## 12. Future Enhancements

- Support for a larger vocabulary of sign gestures.
- Word and sentence formation.
- Text-to-speech voice output.
- Mobile application integration.
- Improved recognition accuracy.
- Portable and wearable implementation.

## 13. Project Information

**Project Name:** Sign2Speech – Your Signs, Our Voice

**Domain:** Embedded Systems and IoT

**Controller:** ESP32 and ESP32-CAM

**Display:** I2C OLED Display

**Project Contribution:** Hardware connections and 3D printing.

---

Developed as an embedded systems project.
