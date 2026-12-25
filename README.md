# ESP32 Wi-Fi Network Scanner

## Project Overview
The ESP32 Wi-Fi Network Scanner is a simple wireless network scanning project developed using the ESP32 microcontroller. It detects nearby Wi-Fi networks and displays their network names (SSID), signal strength (RSSI), and security status through the Serial Monitor.

This project demonstrates the built-in Wi-Fi capabilities of ESP32 and provides a basic understanding of wireless network discovery.

## Hardware Requirements
- ESP32 DevKit V1

## Software Requirements
- Arduino IDE
- Wokwi ESP32 Simulator
- ESP32 Wi-Fi Library

## Features
- Scans nearby Wi-Fi networks.
- Detects available network names (SSID).
- Displays Wi-Fi signal strength (RSSI).
- Identifies network security status.
- Automatically repeats scanning every 5 seconds.
- Displays results through the Serial Monitor.

## Working Principle
1. ESP32 initializes its built-in Wi-Fi module.
2. It enters Station Mode (WIFI_STA).
3. The Wi-Fi scanner searches for nearby wireless networks.
4. It retrieves the SSID, RSSI, and encryption information.
5. The results are displayed in the Serial Monitor.
6. The scanning process repeats every 5 seconds.

## Wokwi Simulation
**Simulation Link:** https://wokwi.com/projects/305569599398609473

## Expected Serial Monitor Output
```text
Initializing WiFi...
Setup done!
Scanning...
Scan done!

3 networks found
1: WiFi_Network (-45)*
2: Guest_WiFi (-65)
3: Home_Network (-72)*

Scanning...
```

*Note: Network names and signal strengths above are illustrative.*

## Applications
- Basic wireless network discovery.
- Learning ESP32 Wi-Fi functionality.
- IoT development and experimentation.
- Understanding wireless signal strength.

## Future Improvements
- Display detected networks on an OLED screen.
- Add a Wi-Fi signal strength indicator.
- Create a web-based monitoring dashboard.
- Store scanned network information for analysis.

## Author
**Ashok Kumar S**  
Electronics and Communication Engineering

## License
This project is intended for educational and learning purposes.
