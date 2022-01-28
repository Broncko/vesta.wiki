# Openhab

## Zweck

## Betrieb
Web-UI erreichbar auf Port 8080

# Zigbee2MQTT

## Zweck
Brücke zwischen Geräten die das Zigbee Protokoll sprechen und dem MQTT Broker (siehe Mosquitto)

## Betrieb
Web-UI erreichbar auf Port 8081

# Mosquitto

## Zweck
Dient als Messagebus für alle Geräte und Services (openhab, zigbee2mqtt, nodered, etc.) die über MQTT kommunizieren können.

## Betrieb
Lauscht auf Port 1833

# Node-red

## Zweck
Bietet eine UI um Regelbasierte Abläufe zu erstellen und auszuführen

## Betrieb
Web-UI lauscht auf Port 1880

# Homegear

## Zweck
Stellt eine Schicht zur Konnektivität via Funk-Protokollen (eg. 868MHz, 433MHz, etc.) dar. Integriert EQ3 Komponenten (Homematic, Max!)

## Betrieb