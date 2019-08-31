This guide goes through the steps required to install and configure an end to end scenario, for a LoRa network. 

# Scenario
```
 (|)_______           (|)________            _____________
  | Rak811 | - - - - - | Rak833  | - - - - - | LoRa Server |
  |________|           |_________|           |    stack    |
     RPi3                 RPi3               |_____________|
```
## Hardware

- Lora Gateway - Raspberry Pi 3 Model B v1.2 with the Pisupply LoRa gateway module (sx1301)
- Lora Module - Raspberry Pi 3 Model B v1.2 with the PiSupply Lora module (rak811)
- Lora Server - Laptop running the loraserver.io stack (version 3)


## LoRa Gateway

We need to install the LoRa Gateway that handles the sx1301 chip (concentrator) and the packet forwarder that pushes the packets to the LoRa Server.

```
git clone https://github.com/Lora-net/lora_gateway.git
cd lora_gateway
make all

git clone https://github.com/Lora-net/packet_forwarder.git
cd packet_forwarder
make all

cd ../lora_gateway
./reset_lgw.sh start 22

cd ../packet_forwarder/lora_pkt_fwd
./update_gwid.sh local_conf.json



```
