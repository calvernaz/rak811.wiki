This guide goes through the steps required to install and configure an end to end scenario, for a LoRa network. 

# Scenario
```

  Lora Module          LoRa Gateway             LoRa Server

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

Update the `global_conf.json` configuration and use the *IP* where the server is running.

```
    "gateway_conf": {
        "gateway_ID": "",
        "server_address": "IP_LORA_SERVER",
        "serv_port_up": 1700,
        "serv_port_down": 1700,
        "keepalive_interval": 10,
        "stat_interval": 30,
        "push_timeout_ms": 100,
        "forward_crc_valid": true,
        "forward_crc_error": false,
        "forward_crc_disabled": false
    }
```

Run the packet forwarder,

```
./lora_pkt_fwd
```

## LoRa Server

[LoRaServer docker-compose.yml](https://gist.github.com/calvernaz/e2c37f7c4add34848e9bd16c944c75a8)
[Docker compose environment] (https://gist.github.com/calvernaz/8ba659a43bf5d547f4276f3ba3a3c1c9)

## Lora Module

```
git clone https://github.com/calvernaz/rak811.git
cd rak811/examples
sudo go run main.go
```