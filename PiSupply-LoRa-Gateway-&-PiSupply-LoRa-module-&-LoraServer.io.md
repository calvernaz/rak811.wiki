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

```
version: '2.2'
services:
  mysql:
    container_name: mysql
    image: bitnami/mysql:latest
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_USER=admin
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
      - MYSQL_DATABASE=livedata
    ports:
      - 3306:3306
    expose:
      - 3306
    networks:
      - livedatanet
    volumes:
      - mysqldata:/var/lib/mysql
    restart: always

  flyway:
    image: boxfuse/flyway:5.2.4
    environment:
      - FLYWAY_PASSWORD=${MYSQL_ROOT_PASSWORD}
    command: -url=jdbc:mysql://mysql -schemas=test -user=root -connectRetries=60 migrate
    volumes:
      - ./db/scripts/:/flyway/sql
    depends_on:
      - mysql
    networks:
      - livedatanet

  redis:
    container_name: redis
    image: bitnami/redis:latest
    environment:
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    networks:
      - livedatanet
    sysctls:
          net.core.somaxconn: '511'
    volumes:
      - redisdata:/data
    restart: always

  loraserver:
    image: loraserver/loraserver:${LORA_VERSION}
    container_name: lora-server
    networks:
      - livedatanet
    volumes:
      - ./configuration/loraserver:/etc/loraserver

  appserver:
    image: loraserver/lora-app-server:${LORA_VERSION}
    container_name: lora-app-server
    networks:
      - livedatanet
    ports:
      - 9080:8080
    volumes:
      - ./configuration/lora-app-server:/etc/lora-app-server

  gatewaybridge:
    image: loraserver/lora-gateway-bridge:${LORA_VERSION}
    container_name: gateway-bridge
    networks:
      - livedatanet
    ports:
      - 1700:1700/udp
    environment:
      - INTEGRATION.MQTT.AUTH.GENERIC.SERVER=tcp://mosquitto:1883
      - INTEGRATION.MQTT.AUTH.GENERIC.USERNAME=livesense
      - INTEGRATION.MQTT.AUTH.GENERIC.PASSWORD=${MQTT_PASSWORD}
    volumes:
      - ./configuration/lora-gateway-bridge:/etc/lora-gateway-bridge

  geoserver:
    image: loraserver/lora-geo-server:${LORA_VERSION}
    container_name: lora-geo-server
    environment:
      - GEO_SERVER.BACKEND.NAME=collos
    networks:
      - livedatanet
    volumes:
      - ./configuration/lora-geo-server:/etc/lora-geo-server

  postgresql:
    image: postgres:9.6-alpine
    container_name: postgresql
    networks:
      - livedatanet
    volumes:
      - ./configuration/postgresql/initdb:/docker-entrypoint-initdb.d
      - postgresqldata:/var/lib/postgresql/data

  mosquitto:
    image: eclipse-mosquitto
    container_name: mosquitto
    networks:
      - livedatanet
    ports:
      - 1883:1883
    volumes:
      - ./configuration/mosquitto:/mosquitto/config

networks:
  livedatanet:

volumes:
  mysqldata:
  redisdata:
  postgresqldata:
```



## Lora Module

```
git clone https://github.com/calvernaz/rak811.git
cd rak811/examples
sudo go run main.go
```