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

The LoRa Server can be installed using docker compose.

```
git clone https://github.com/brocaar/loraserver-docker.git
cd loraserver-docker
docker-compose up -d
```

Open the [Lora App Server](http://localhost:9080):
 * Create a network server (name and dns _"lora-server:8000"_)
 * Create a service and a device profile
  ** Open the "Join OTAA/ABP" tab on the device profile and set the option "Device supports OTAA".
 * Create a gateway and use the "Gateway id" created during the setup of the LoRa Gateway.
 * Create an application 

## Lora Module

To test the setup before we start developing a full fledge application, we can run an example,

```
git clone https://github.com/calvernaz/rak811.git
cd rak811/examples
sudo go run main.go
```