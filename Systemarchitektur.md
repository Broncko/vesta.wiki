# Architekturziele

## Hardware und Komponenten
* Das smarthome wird auf einem Raspberry pi 4 2GB betrieben
* Komponenten müssen über folgende Standards/Protokolle eingebunden werden können:
    * Zigbee
    * MQTT
    * Max & Homematic über 868MHz Funk (BidCos)
    * Infrarot
* Neue Komponenten müssen einfach angebunden werden können
* Einfache replizierbar: Wenn der Pi abfackelt einfach neu aufzusetzen

## Bedienbarkeit (WAF)
- Regeln sollen grafisch erstellt werden können (node red)
- Steuerung des Smarthomes per App (Funke und Tablet)

## Daten
- Nachrichten sollen in einem Datasink gesammelt werden zur späteren Auswertung

# Komponentensicht

[[https://github.com/Broncko/vesta/blob/main/doc/smarthome%20systemarchitektur.png|Überblick Systemarchitektur]]

# Bausteinsichten