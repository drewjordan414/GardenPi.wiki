# Raspberry Pi I2C Setup Guide

## 1. Enable I2C Interface

Before you can use I2C, you'll need to enable it:

1. Open the Raspberry Pi configuration tool:
   ```bash
   sudo raspi-config
2. Navigate to Interface Options.
3. Select I2C and choose <Yes> to enable it.
4. Exit the configuration tool and reboot your Raspberry Pi

## 2. Install I2C Utilities
To work with I2C devices, it's helpful to have some basic utilities installed:

```bash 
sudo apt-get update
```
```bash
sudo apt-get install -y i2c-tools
```

## 3. Detect Connected I2C Devices
After setting up, you can detect I2C devices connected to your Raspberry Pi:

```bash 
i2cdetect -y 1
```

## 4. Install Necessary Python Libraries
1. Adafruit Blinka
Adafruit Blinka is the CircuitPython compatibility layer for Raspberry Pi. Install it:
```bash 
sudo pip3 install adafruit-blinka
```
2. Adafruit SHT4x
To interface with the SHT4x series of temperature and humidity sensors, install the Adafruit SHT4x library:
```bash 
sudo pip3 install adafruit-circuitpython-sht4x
```



