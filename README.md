
# Bluetooth Terminal App

An Android application that allows communication between an Android device and external Bluetooth-enabled hardware devices.

This project works as a Bluetooth terminal where users can connect with Bluetooth devices, send commands, and receive real-time data.

The main purpose of this project is to understand Android Bluetooth communication and hardware device integration.

## 📱 Project Overview

Bluetooth Terminal App provides a simple interface to:

- Scan available Bluetooth devices
- Connect with paired Bluetooth devices
- Send data from Android to hardware
- Receive data from hardware
- Display incoming messages in real time

This type of application is useful for communicating with:

- Arduino projects
- HC-05 / HC-06 Bluetooth modules
- Embedded systems
- IoT devices
- Sensor-based projects
- Medical devices prototype communication

## 🚀 Application Flow

Bluetooth Hardware Device
|
|
Bluetooth
|
|
Android Bluetooth Terminal App
|
|
Send / Receive Data
|
|
Display Output

## ✨ Features

### Bluetooth Connection

- Discover nearby Bluetooth devices
- Connect with selected device
- Maintain active Bluetooth communication


### Data Communication

- Send commands to connected devices
- Receive incoming data
- Display real-time communication logs


### Terminal Interface

- Simple terminal-style UI
- Message history
- Continuous data monitoring

## 🛠️ Technologies Used

- Android Studio
- Java 
- Android Bluetooth API
- Bluetooth Classic (SPP)
- Gradle

## 📂 Project Structure

BluetoothTerminalApp

│
├── app
│
├── java
│    │
│    ├── MainActivity
│    ├── BluetoothService
│    └── DeviceConnection
│
├── res
│    │
│    ├── layouts
│    └── drawable
│
└── AndroidManifest.xml

## 🔄 Communication Process

### 1. Device Discovery

The application searches available Bluetooth devices.

```

Android Phone
|
↓
Bluetooth Adapter
|
↓
Available Devices

### 2. Connection

After selecting a device:

```

Android App
|
↓
Bluetooth Socket
|
↓
External Device


### 3. Data Transfer

Sending:

Android App

"START"


 ↓

Bluetooth
 ↓
```
Hardware Device

Receiving:

Hardware Device

Sensor Data

Bluetooth

Android App

## 🎯 Learning Objectives

Through this project, I learned:

- Android Bluetooth communication
- Device discovery
- Bluetooth socket programming
- InputStream and OutputStream handling
- Real-time data handling
- Hardware and software communication

## 🔮 Future Improvements
Planned features:

- [ ] Bluetooth Low Energy (BLE) support
- [ ] Data logging
- [ ] CSV export
- [ ] Live graph visualization
- [ ] Sensor data monitoring
- [ ] IoT device integration

## 📸 Screenshots


![Device List](screenshots/bluetooth_devices.jpeg)

## 👨‍💻 Author
**Chandrakant Mali**
