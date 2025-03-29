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

![image](https://github.com/user-attachments/assets/ede30bfb-e4da-4007-b6f7-6842afbc2bdc)
**Figura 1**: red RFID para el inventario de herramientas

## Dispositivos utilizados
1. Switch central (conectando todos los dispositivos).
2. Servidor MQTT Broker (gestiona la comunicación entre dispositivos).
3. 2 PCs (Cliente MQTT y Cliente MQTT en la estación de trabajo).
4. 4 Lectores RFID (ubicados en estaciones de trabajo y el área de inventario).

## Direcciones IP y asignación de red

| Elemento                    |  IPV4 Address          |
|-----------------------------|------------------------|
| Server0                     | 1.0.0.1/8              | 
| MQTT Client                 | 1.0.0.10/8             | 
| MQTT Broker                 | 1.0.0.5/8              |
| Inventario de Herramientas  | 1.0.0.9/8              | 
| Puesto de Trabajo 1         | 1.0.0.3/8              | 
| Puesto de Trabajo 2         | 1.0.0.7/8              | 
| Puesto de Trabajo 3         | 1.0.0.8/8              | 
---

# 3. Configuración del protocolo MQTT

## Broker MQTT
El broker central recibe y distribuye mensajes entre los clientes suscritos.

## Clientes MQTT
Los lectores RFID publican mensajes en el tópico `rfid/scan`, indicando los identificadores de las tarjetas RFID escaneadas.

### Ejemplo de mensajes MQTT
```json
{"topic": "rfid/scan", "payload": "1001,2,WS1"}
{"topic": "rfid/scan", "payload": "1002,2,WS1"}l
{"topic": "rfid/scan", "payload": "1003,2,WS1"}