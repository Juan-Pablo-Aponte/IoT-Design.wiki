Durante el diseño e implementación de la red IoT para la gestión de herramientas en la empresa, enfrentamos varios desafíos que requirieron soluciones técnicas y organizativas. A continuación, se detallan los principales problemas encontrados y las estrategias adoptadas para resolverlos.

## Problemas identificados y soluciones implementadas

### 1. Configuración y compatibilidad del protocolo MQTT:  Inicialmente, tuvimos dificultades en la comunicación entre los lectores RFID y el servidor central debido a configuraciones incorrectas del broker MQTT, pero para solucionar esto resvisamos la configuración del broker y de esta forma nos aseguramos que los clientes MQTT estuvieran correctamente suscritos a los tópicos adecuados. Además, probamos la conexión utilizando herramientas de depuración como MQTT Explorer.

### 2. Latencia en la transmisión de datos
Se detectó un retardo en la actualización de la ubicación de las herramientas al pasar la tarjeta RFID, por lo tanto para solucionar esto, se optimizó el tamaño de los mensajes enviados a través de MQTT y se verificó la estabilidad de la red Ethernet para minimizar el tiempo de respuesta.

