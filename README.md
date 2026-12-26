# Smart-helmet-
Iot based Smart helmet for accident detection and emergency alerts


The Smart Helmet is an ESP32-based embedded system designed to detect possible accident-like events and initiate an emergency alert process.

The system uses motion sensors to monitor sudden changes in acceleration and angular velocity. When the programmed detection conditions are met, the system starts a confirmation period during which the rider can cancel the alert using a push button.

If the alert is not cancelled within the specified time, the system attempts to send an emergency SMS and initiate a phone call through a GSM module.

A GPS module is also integrated into the design to obtain the rider’s location and generate a Google Maps link when a valid GPS signal is available.

The project aims to explore how embedded systems and wireless communication can contribute to rider safety.

# Problem Statement

In the event of a road accident, a rider may be unable to immediately contact family members or emergency contacts.

The Smart Helmet prototype explores an automated approach to detecting a possible accident and notifying a predefined contact, reducing the need for the rider to manually initiate communication.

# Objectives

 * Detect sudden motion changes using an inertial sensor.
 * Identify possible accident-like events using programmed thresholds.
 * Provide a confirmation period to reduce false alerts.
 * Allow manual cancellation through a push button.
 * Attempt emergency SMS and phone-call communication using GSM.
 * Obtain location information through GPS when a valid fix is available.

# Hardware Components

Component	Purpose
* ESP32	-Main microcontroller
* MPU-series motion sensor	Measures acceleration and angular velocity
* GPS Module-	Provides location coordinates
* GSM Module-	Enables SMS and phone-call communication
* LED	-Indicates a pending emergency alert
* Push Button-	Allows cancellation of a false alert
* Breadboard and Jumper Wires	Circuit connections
* Helmet / Prototype Enclosure	Physical prototype structure

# Software and Technologies

* Programming Language: Embedded C++ (Arduino framework)
* Microcontroller Platform: ESP32
* Libraries: Wire.h, TinyGPSPlus.h, HardwareSerial.h, math.h
* Communication: I²C and UART serial communication
* GSM Communication: AT commands

# Working Principle

The system follows these main stages:

1. Initialisation: The ESP32 initialises the connected sensors and communication modules.
2. Motion Monitoring: The motion sensor continuously provides acceleration and gyroscope readings.
3. Event Detection: The ESP32 compares the measured values with predefined thresholds.
4. Confirmation Period: When a possible accident is detected, the LED indicates a pending alert and a 15-second confirmation period begins.
5. Alert Cancellation: The rider can press the push button to cancel the pending alert.
6. Emergency Notification: If the alert is not cancelled, the system attempts to send an SMS and initiate a phone call through the GSM module.


# Testing and Observations

The prototype development involved sensor integration, motion monitoring, alert detection and cancellation logic.

The GPS module was reported defective during testing; therefore, successful GPS location acquisition could not be validated.

GSM message delivery and call completion should be considered verified only where supported by actual test evidence.

# Limitations

* GPS functionality requires further hardware validation.
* Threshold-based detection may produce false alerts.
* Sensor calibration and mounting orientation affect readings.
* GSM communication depends on network availability and stable power.
* The prototype has not been certified as a safety device.

# Future Scope

* Improve accident-detection accuracy through sensor calibration and signal processing.
* Integrate a reliable GPS module.
* Develop a companion mobile application.
* Add battery-level monitoring and power optimisation.
* Improve the physical enclosure and hardware integration.
* Conduct extensive controlled testing for reliability.

# Conclusion

The Smart Helmet project demonstrates the integration of embedded sensing, microcontroller-based processing and wireless communication in an accident-alert prototype.

It provides a foundation for exploring connected safety systems and further development in IoT and embedded electronics.


<img width="798" height="1201" alt="working prototype" src="https://github.com/user-attachments/assets/78553066-665c-4f11-b5a0-f16a6256f199" />

<img width="3120" height="4160" alt="final 2" src="https://github.com/user-attachments/assets/5f45ca62-e015-4574-bec1-75132cf25586" />


⸻
