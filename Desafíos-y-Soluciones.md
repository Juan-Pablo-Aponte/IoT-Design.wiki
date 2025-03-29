Durante el diseño e implementación de la red IoT para la gestión de herramientas en la empresa, enfrentamos varios desafíos que requirieron soluciones técnicas y organizativas. A continuación, se detallan los principales problemas encontrados y las estrategias adoptadas para resolverlos.

## Problemas identificados y soluciones implementadas

### 1. Configuración y compatibilidad del protocolo MQTT:  
Inicialmente, tuvimos dificultades en la comunicación entre los lectores RFID y el servidor central debido a configuraciones incorrectas del broker MQTT, pero para solucionar esto resvisamos la configuración del broker y de esta forma nos aseguramos que los clientes MQTT estuvieran correctamente suscritos a los tópicos adecuados. Además, probamos la conexión utilizando herramientas de depuración como MQTT Explorer.

### 2. Escoger la tecnologia de comunicación:

Para comenzar evaluamos varias tecnologías para el control de herramientas, incluyendo códigos de barras, NFC, Wifi, Bluetooth y RFID, Para finalmente decidirnos por RFID debido a su bajo costo, facilidad de implementación y la posibilidad de realizar lecturas sin contacto directo, lo que optimiza el flujo de trabajo en la empresa.

### 3. Falta de información:

En las primeras etapas del diseño, no se contaba con suficiente información sobre el uso de protocolos IoT y la configuración de MQTT en Cisco Packet Tracer. Pero no quedo mas que realizar investigaciones mas exhaustivas en documentación oficial y foros especializados, además de pruebas en simulación para comprender mejor la implementación.

## Fuentes de Información

[1] H. Al-Sarawi, M. Anbar, K. Alieyan, y M. T. Alzubaidi, "Internet of Things (IoT) communication protocols: Review", EURASIP Journal on Wireless Communications and Networking, vol. 2019, no. 1, p. 129, 2019. [En línea]. Disponible: https://link.springer.com/article/10.1186/s13638-019-1402-8

[2] L. Chen, "Research on application of RFID technology in logistics and supply chain management", Upfiles, 2016. [En línea]. Disponible: https://upfiles.heclouds.com/123/ueditor/2016/07/14/184e2dd5bc35bd9de59abc740665faac.pdf

[3] K. Finkenzeller, "RFID Handbook: Fundamentals and applications in contactless smart cards and identification", Sensor Review, vol. 26, no. 2, pp. 133-138, 2006. [En línea]. Disponible: https://www.emerald.com/insight/content/doi/10.1108/02602280610675474/full/html
