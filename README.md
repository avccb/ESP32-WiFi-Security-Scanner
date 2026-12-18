# ESP32 Wi-Fi Security Scanner

**Developer:** Ariel Vivar  
**Course:** CSN 150 – Cybersecurity Final Project

## Project Overview

The ESP32 Wi-Fi Security Scanner is a wireless network monitoring tool that detects nearby Wi-Fi networks and displays their information through a local web dashboard. It identifies unsecured networks and outdated encryption protocols that may present security risks.

## Equipment and Software

- ESP32-CAM
- USB programmer
- USB data cable
- Windows computer
- Arduino IDE
- Microsoft Edge

## Resources

- Arduino IDE: https://www.arduino.cc/en/software
- ESP32 documentation: https://docs.espressif.com/projects/arduino-esp32/en/latest/
- Arduino WiFiScan example
- Arduino HelloServer example
- AI assistance: ChatGPT

## Project Features

- Wireless network scanning
- Network name (SSID) detection
- Signal strength monitoring (RSSI)
- Wi-Fi channel identification
- Encryption type identification
- Security classifications and warnings
- Local web dashboard
- Scan Again button

## Installation and Configuration

1. Connected the ESP32-CAM to my computer using a USB data cable.
2. Opened Arduino IDE and selected AI Thinker ESP32-CAM and COM3.
3. Opened the WiFiScan example.
4. Verified and uploaded the example to test wireless network scanning.
5. Opened Serial Monitor and confirmed that nearby networks were detected.
6. Created a new sketch named ESP32_WiFi_Security_Scanner.
7. Combined Wi-Fi scanning, access point mode, and web server functionality.
8. Created a web dashboard using HTML and CSS.
9. Verified and uploaded the customized code.
10. Opened Serial Monitor at 115200 baud and obtained the IP address 192.168.4.1.
11. Connected my computer to the ESP32-Security-Scanner Wi-Fi network.
12. Accessed the dashboard through Microsoft Edge.
13. Tested the Scan Again button successfully.

## Problems and Solutions

**Problem 1:** The ESP32 camera had previously failed to initialize with error 0x106.

**Solution:** I designed the security scanner without requiring the camera sensor.

**Problem 2:** Serial Monitor displayed a core dump data check error.

**Solution:** The warning did not prevent the scanner or HTTP server from starting.

**Problem 3:** The browser performed a Google search instead of opening the local IP address.

**Solution:** I opened the correct IP address directly using Windows Run.

**Problem 4:** The browser displayed a network connection interruption.

**Solution:** I checked the Wi-Fi connection and retried accessing the dashboard until it loaded successfully.

## Testing and Results

During testing, the scanner detected 13 nearby wireless networks.

- Networks detected: 13
- Encrypted networks: 13
- Unsecured networks: 0
- Legacy security networks: 0
- Unknown encryption types: 0

The dashboard successfully displayed the network information, and the Scan Again button worked correctly.

## Limitations

The scanner only supports 2.4 GHz Wi-Fi networks. Encryption type alone does not guarantee that a network is secure. The unsecured-network warning was implemented but was not tested against an actual open network.

## Screenshots

<img width="2559" height="1439" alt="Screenshot 2026-12-18 145503" src="https://github.com/user-attachments/assets/51f31f06-e8e5-4453-8cb1-810ea00d680b" />
<img width="1305" height="1439" alt="Screenshot 2026-12-18 144518" src="https://github.com/user-attachments/assets/51d93a8f-41d5-4034-93c5-c04fa10bc454" />
<img width="1255" height="1439" alt="Screenshot 2026-12-18 143744" src="https://github.com/user-attachments/assets/27df73f5-66fd-41d0-a621-c47035a0d1f2" />


## Final Report

I successfully developed a wireless network security monitoring tool using an ESP32-CAM and Arduino IDE. The project allowed me to combine wireless network scanning, access point configuration, web server programming, and cybersecurity concepts.

The scanner successfully identified nearby networks and displayed their security information through a local web dashboard. This project helped me understand wireless network monitoring and the importance of encryption in cybersecurity.
