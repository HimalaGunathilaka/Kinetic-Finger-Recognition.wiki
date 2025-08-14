# Kinetic-Finger-Recognition
The project is aming to use finger tapping and motion for symbol recognition and drawing.
# About the project
---
The hand is the most frequently used organ of the body for performing fine tasks. This project aims to leverage that by recognizing drawn symbols and aiding digital drawing through hand gestures.

The system involves building a glove-like wearable device capable of detecting taps and finger movements on a surface.

## Functional objectives

| Function                                                  | Module or feature of use                                                                                                                                                                                                                                                          |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identifying taps                                          | ![Piezo Sensor Plate 35mm](https://img.drz.lazcdn.com/static/lk/p/05ac26c5149de16ac768cda79522c684.jpg_720x720q80.jpg_.webp)<br><br> Piezo Sensor                                                                                                                                 |
| Identifying the motion of a finger on surface  (Option 1) | Optical Sensor  [](https://tronic.lk/shop/products)<br><br>[![ADNS-9800 Optical Sensor with ADNS-6190-002 Lens](https://tronic.lk/assets/uploads/80d5fb78c6c2f0a1dc40f053c3c52956.jpg)](https://tronic.lk/product/adns-9800-optical-sensor-with-adns-6190-002-lens#)              |
| (Option 2)                                                | Accelerometer  [](https://tronic.lk/shop/products)<br><br>[![ADXL345 Triple Digital Accelerometer Module for Arduino](https://tronic.lk/assets/uploads/6450b2bc95ac186b86a6d8ee0cc57627.jpg)](https://tronic.lk/product/adxl345-triple-digital-accelerometer-module-for-arduino#) |
| Mode of communication                                     | Plan to use ESP32-S3 super mini, since it is small and has inbuilt BLE capability. ![ESP32-S3 Super Mini](https://www.duino.lk/wp-content/uploads/2025/04/COM0320-5.jpg)

# Timeline

| Week  | Objective                                                                                                                                                                                                                          |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1~2   | Mount an accelerometer on finger and test if reliable motion capture can be done. Otherwise roll back to optical sensor module. (Decide both ways are infeasible and complex for the time limit) Decided to go with piezo sensors. |
| 2~3   | Calibrate and test piezo senors on detection of taps. (Make the safety circuit for them as well)                                                                                                                                   |
| 3~4   | Capture events for a specific time creating a compiled string. Map that string to character from the computer.                                                                                                                     |
| 4~5   | Re-module the enclosure.                                                                                                                                                                                                           |
| 5~6   | Make UI and update the enclosure.                                                                                                                                                                                                  |
| 6~7   | Find a better way to map the keys.                                                                                                                                                                                                 |
| 7~8   | Make better capping for the piezo sensors                                                                                                                                                                                          |
| 8~9   | Move from serial communication to wireless communication. Send a compiled string from BLE.                                                                                                                                         |
| 9~10  | Attach a battery and isolate the physical device.                                                                                                                                                                                  |
| 10~11 | For further updates and debugging                                                                                                                                                                                                  |
| 11~12 | For further updates and debugging                                                                                                                                                                                                  |

# Weekly Updates
# Hardware Architecture diagram
<img  style="width: 50%; height: auto;" alt="Blank diagram - Page 1(8)" src="https://github.com/user-attachments/assets/970c6d3e-9c0d-44fc-bd28-13e9fe37d7bb" />

# Software Architecture diagram
<img  style="width: 50%; height: auto;" alt="Blank diagram - Page 1(9)" src="https://github.com/user-attachments/assets/cc3a8c56-0895-4f5f-9494-3fc3ce58d3fd" />

# State diagram
<img  style="width: 50%; height: auto;" alt="Blank diagram - Page 1(13)" src="https://github.com/user-attachments/assets/1d8a8098-cb65-41e2-a59d-0925af861028" />

# Data flow diagram
<img  style="width: 50%; height: auto;" alt="Blank diagram - Page 1(11)" src="https://github.com/user-attachments/assets/8dca549f-2946-4432-b98b-79e928876457" />

# Flow chart
<img  style="width: 50%; height: auto;" alt="Blank diagram - Page 1(12)" src="https://github.com/user-attachments/assets/61051510-4c60-404d-a7cc-ed2dccf126d4" />
