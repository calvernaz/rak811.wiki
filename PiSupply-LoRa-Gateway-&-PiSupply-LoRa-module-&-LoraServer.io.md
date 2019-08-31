This guide goes through the steps required to install and configure an end to end scenario, for a LoRa network. 

# Scenario
```
 (|)_______           (|)_________            _____________
  | Rak811 | - - - - - | LoRa Gw | - - - - - | LoRa Server |
  |________|           |_________|           |    stack    |
     RPi3                 RPi3               |_____________|
```
## Hardware

- Lora Gateway - Raspberry Pi 3 Model B v1.2 with the Pisupply LoRa gateway module (sx1301)
- Lora Module - Raspberry Pi 3 Model B v1.2 with the PiSupply Lora module (rak811)
- Lora Server - Laptop running the loraserver.io stack (version 3)