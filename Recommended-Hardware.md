The below list is the Hardware I use for my Alarm and can recommend them first hand.
- [Raspberry Pi 4 model B (4GB)](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/specifications/): To run Homebridge and MQTT Server
- [Sonoff RF Bridge](https://sonoff.tech/product/accessories/433-rf-bridge  "Sonoff RF Bridge"): Flashed with Tasmota. Receives 433Mhz RF Messages from sensors and sends to MQTT.
- [Indoor PIR Sensor](https://www.banggood.com/SONOFF-PIR2-Wireless-Infrared-Detector-Dual-Infrared-PIR-Motion-Sensor-Module-p-1227759.html "Sonoff Indoor PIR2 Sensor"): 433Mhz Wireless Indoor PIR - Model CT60
- [Outdoor PIR Sensor](https://www.banggood.com/PIR-Outdoor-Wireless-433-Waterproof-Infrared-Detector-Dual-Infrared-Motion-Sensor-For-Smart-Home-Security-Alarm-System-Work-With-SONOFF-RF-Bridge-433-p-1534707.html "Sonoff Outdoor PIR Sensor"): 433Mhz Wireless **Waterproof** Outdoor PIR - Model CT70
- [Digoo Door and Window Sensor](https://www.banggood.com/DIGOO-433MHz-New-Door-Window-Alarm-Sensor-for-HOSA-HAMA-Smart-Home-Security-System-Suit-Kit-p-1388985.html "Digoo Door and Window Sensor"): Digoo 433MHz Door & Window Alarm Sensor
- [Digoo Siren](https://www.banggood.com/Digoo-DG-ROSA-433MHz-Wireless-Standalone-Alarm-Siren-Multi-function-Security-Systems-Host-p-1169577.html "Digoo Siren"): Digoo DG-ROSA 433MHz Wireless DIY Standalone Alarm Siren
- [Digoo Keyfob](https://www.banggood.com/DIGOO-DG-HOSA-Wireless-Remote-Controller-for-Smart-Home-Security-Alarm-System-Kits-p-1163122.html "Digoo Keyfob"): Digoo DG-HOSA Wireless Remote Controller (Black or White)

## Notes on Keyfob and Siren Support:
- Maximum of 4 Keyfobs can be linked to the RF Bridge
- You *don't* need to have a siren to use a keyfob with HomeKit, however, you *do* need to have a keyfob to use a siren
- The Sonoff RF Bridge will receive codes from a keyfob on the same topic as the sensors without any linking.
- If you have a siren you need to link your Keyfob to **both** your Sonoff RF Bridge and the Siren.
    - Once linked you will be able to arm, disarm or trigger the siren from the keyfob and/or HomeKit.
    - To link the keyfob to the siren follow the instructions of the siren
    - To link the remote to the RF Bridge (to be able to use the siren with HomeKit) publish the value `2` to `cmnd/rfbridge/rfkeyX` (replace X with a value from 1-16) then press the button on the remote you wish to link (e.g. Away Arm or SOS etc).