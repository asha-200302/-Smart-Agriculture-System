# Smart Agriculture Irrigation System 🌱

## Overview

An IoT-based irrigation system using ESP32, Soil Moisture Sensor, Relay Module, Water Pump, and Blynk IoT. The system automatically waters plants based on soil moisture levels and supports manual control through the Blynk app.

## Components

* ESP32
* Soil Moisture Sensor
* Relay Module
* Water Pump
* Blynk IoT

## Pin Connections

```cpp
#define SOIL_PIN 32
#define RELAY_PIN 25
```

## Features

* Automatic irrigation
* Manual pump control
* Real-time soil monitoring
* Wi-Fi connectivity using ESP32
* Blynk IoT integration

## Working

```cpp
if (moisture > 2000)
{
    digitalWrite(RELAY_PIN, HIGH); // Pump ON
}
else
{
    digitalWrite(RELAY_PIN, LOW);  // Pump OFF
}
```

## Author

Gayathri J S

Saraswathi

Asha C

Swapna D N
