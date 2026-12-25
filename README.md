# ESP32 Smart Biometric Attendance and Time Tracking System

## Project Overview

The Smart Biometric Attendance and Time Tracking System is an IoT-based attendance management solution developed using the ESP32 microcontroller and R307 fingerprint sensor.

The system identifies individuals through fingerprint authentication and automatically records their attendance details in Google Sheets. It maintains each person's name, date, check-in time (IN), check-out time (OUT), and total working duration.

The project aims to make attendance management more secure, accurate, automated, and efficient by reducing manual attendance recording.

## Features

- Fingerprint-based biometric authentication.
- Individual identification using the R307 fingerprint sensor.
- Real-time attendance status displayed on an OLED screen.
- Automatic check-in (IN) and check-out (OUT) recording.
- Automatic calculation of attendance duration.
- Online attendance storage using Google Sheets.
- ESP32-based Wi-Fi connectivity.
- Centralized attendance record management.

## Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| R307 Fingerprint Sensor | Biometric identification |
| 0.96-inch OLED Display | Displays attendance information |
| Connecting Wires | Hardware connections |
| USB Power Supply | Power source |

## Software and Technologies

- Arduino IDE
- Embedded C / C++
- ESP32 Wi-Fi
- Adafruit SSD1306 Library
- Adafruit GFX Library
- Google Sheets
- Google Apps Script
- Wokwi Simulator

## Working Principle

1. The ESP32 initializes the fingerprint sensor and OLED display.
2. The user places their finger on the R307 fingerprint sensor.
3. The fingerprint is matched with the registered fingerprint database.
4. After successful identification, the person's name is retrieved.
5. The system records the check-in (IN) or check-out (OUT) time.
6. The total attendance duration is calculated.
7. Attendance information is transmitted through Wi-Fi.
8. Google Apps Script processes the data and stores it in Google Sheets.
9. The OLED display shows the attendance confirmation.

## Attendance Data Management

The system stores the following information in Google Sheets:

| Field | Description |
|---|---|
| Person Name | Identified person's name |
| Date | Attendance date |
| Check-In | Entry time |
| Check-Out | Exit time |
| Duration | Total time between IN and OUT |

## System Architecture

```text
R307 Fingerprint Sensor
          |
          v
     ESP32 Controller
          |
     +----+----+
     |         |
     v         v
 OLED Display  Wi-Fi
                 |
                 v
          Google Apps Script
                 |
                 v
            Google Sheets
                 |
                 v
       Attendance Records
```

## Wokwi Simulation

The Wokwi simulation can be used to demonstrate the ESP32, OLED display, and simulated attendance operations.

Simulation: Add your Wokwi project link here.

**Note:** The physical R307 fingerprint sensor is not natively simulated in this prototype. Push buttons can be used to simulate fingerprint identification.

## Applications

- Colleges and educational institutions.
- Offices and workplaces.
- Industrial attendance management.
- Laboratories and research centres.
- Employee working-hour tracking.

## Future Enhancements

- Real-time attendance dashboard.
- Admin authentication and management.
- Attendance report generation.
- Monthly attendance analysis.
- Multiple-user management.
- Cloud-based data visualization.

## Author

**Ashok Kumar S**

Electronics and Communication Engineering

## Project Category

Embedded Systems | Internet of Things (IoT) | Biometric Authentication | Smart Automation

## License

This project is developed for educational and learning purposes.
