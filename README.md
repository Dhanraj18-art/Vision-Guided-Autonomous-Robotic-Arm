Vision-Guided Autonomous Robotic Arm

A robotics project combining computer vision, embedded systems, and servo motor control to perform object detection and automated pick-and-place operations.

Objectives

- Detect objects using a USB camera and OpenCV.
- Process object position using Python.
- Send control commands to an ESP32.
- Control robotic arm joints and gripper using servo motors.
- Develop calibrated pick-and-place operations.

System Architecture

Camera → Python/OpenCV → Object Detection → Motion Planning → ESP32 → Servo Motors → Robotic Arm

Technologies

- Python
- OpenCV
- ESP32
- Embedded C++
- Servo motor control
- Serial communication

Repository Structure

- "firmware/" – ESP32 firmware
- "vision/" – Python computer vision
- "hardware/" – Circuit and wiring documentation
- "docs/" – Project documentation
- "tests/" – Testing files

Development Status

Initial project setup. Hardware integration, calibration, and autonomous movement are planned development stages.

Safety

Use a separate regulated power supply for the servos, with a common ground to the ESP32. Include a physical power-disconnect switch and test movement with conservative limits.

License

MIT
