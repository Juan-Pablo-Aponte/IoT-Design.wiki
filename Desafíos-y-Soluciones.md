Durante el diseño e implementación de la red IoT para la gestión de herramientas en la empresa, enfrentamos varios desafíos que requirieron soluciones técnicas y organizativas. A continuación, se detallan los principales problemas encontrados y las estrategias adoptadas para resolverlos.

## Problemas identificados y soluciones implementadas

### 1. Configuración y compatibilidad del protocolo MQTT:  
Inicialmente, tuvimos dificultades en la comunicación entre los lectores RFID y el servidor central debido a configuraciones incorrectas del broker MQTT, pero para solucionar esto resvisamos la configuración del broker y de esta forma nos aseguramos que los clientes MQTT estuvieran correctamente suscritos a los tópicos adecuados. Además, probamos la conexión utilizando herramientas de depuración como MQTT Explorer.

### 2. Escoger la tecnologia de comunicación:

Para comenzar evaluamos varias tecnologías para el control de herramientas, incluyendo códigos de barras, NFC, Wifi, Bluetooth y RFID, Para finalmente decidirnos por RFID debido a su bajo costo, facilidad de implementación y la posibilidad de realizar lecturas sin contacto directo, lo que optimiza el flujo de trabajo en la empresa.

### 3. Falta de información:

En las primeras etapas del diseño, no se contaba con suficiente información sobre el uso de protocolos IoT y la configuración de MQTT en Cisco Packet Tracer. Pero no quedo mas que realizar investigaciones mas exhaustivas en documentación oficial y foros especializados, además de pruebas en simulación para comprender mejor la implementación.
