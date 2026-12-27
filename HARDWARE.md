# SmartBag – Hardware Documentation

## Hardware Components

- ESP32 Development Board
- RFID Reader (RC522)
- RFID Tags / Cards
- Connecting Jumper Wires
- USB Cable
- Power Supply

## Hardware Working

1. ESP32 acts as the main controller.
2. RFID reader detects RFID tags.
3. ESP32 processes the detected tag information.
4. ESP32 sends data to the Django web application.
5. The application checks detected items and identifies missing items.

## Hardware Connections

The RFID reader is connected to the ESP32 using SPI communication.

**Note:** Exact GPIO pin connections will be documented after verifying the actual circuit.

## Communication

ESP32 communicates with the Django backend through a Wi-Fi connection.

## Future Improvements

- Battery monitoring
- Improved wireless communication
- Better power management
- Real-time hardware monitoring
