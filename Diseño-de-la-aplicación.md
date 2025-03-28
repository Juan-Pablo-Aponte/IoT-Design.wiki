# 1. Visión general del diseño

## Descripción del diseño
La red implementada permite la comunicación entre lectores RFID y un sistema central a través de MQTT, con el objetivo de gestionar un inventario de herramientas en diferentes estaciones de trabajo.

## Tipo de red elegido
La red utiliza Ethernet para la conexión entre dispositivos, lo que garantiza estabilidad y baja latencia en la transmisión de datos.

## Protocolos de red utilizados
- **MQTT:** Protocolo de mensajería liviano utilizado para la comunicación entre los lectores RFID y el sistema central.
- **TCP/IP:** Protocolo base para la conectividad entre dispositivos en la red.
- **Ethernet:** Medio físico para la transmisión de datos entre los dispositivos conectados al switch central.

---

# 2. Arquitectura de la red

## Topología de la red
La red sigue un esquema en estrella, con un switch central que conecta todos los dispositivos.

## Dispositivos utilizados
1. Switch central (conectando todos los dispositivos).
2. Servidor MQTT Broker (gestiona la comunicación entre dispositivos).
3. 2 PCs (Cliente MQTT y Cliente MQTT en la estación de trabajo).
4. 4 Lectores RFID (ubicados en estaciones de trabajo y el área de inventario).

## Direcciones IP y asignación de red
La asignación de direcciones IP no es visible en la imagen, pero se puede asumir que cada dispositivo tiene una dirección IP única dentro de la red local.

---

# 3. Configuración del protocolo MQTT

## Broker MQTT
El broker central recibe y distribuye mensajes entre los clientes suscritos.

## Clientes MQTT
Los lectores RFID publican mensajes en el tópico `rfid/scan`, indicando los identificadores de las tarjetas RFID escaneadas.

### Ejemplo de mensajes MQTT
```json
{"topic": "rfid/scan", "payload": "1001,2,WS1"}
{"topic": "rfid/scan", "payload": "1002,2,WS1"}
{"topic": "rfid/scan", "payload": "1003,2,WS1"}