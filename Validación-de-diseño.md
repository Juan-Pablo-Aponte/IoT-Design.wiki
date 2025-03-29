A través del uso del diseño en Cisco Packet Tracer se válida el funcionamiento del diseño planteado, para ello se procede a iniciar el servidor broker y la máquina cliente, conectando esta a la dirección ip asignada de manera estática junto a las credenciales usuario: admin y contraseña: admin. se establece el tópico concerniente a la lectura por RFID "rfid/scan".

<img src="https://github.com/user-attachments/assets/aeaed98c-4ae8-4bbc-a349-619e2838bc21" width="500">
<img src="https://github.com/user-attachments/assets/08bad034-3a30-4301-916e-a25b353361db" width="500">

Análogamente, se conectan como clientes los lectores RFID para cada estación de trabajo y del inventario de herramientas, dentro de la programación de las tarjetas que se asignan a las herramientas se encuentra asignado al mismo tópico al que está suscrito el cliente del broker. Es importante que tanto publicadores como suscriptores se encuentren como clientes desde la vista del servidor broker, pues para que el modelo publish/subcribe se deben tener a todos los dispositivos conectados al mismo broker.

<img src="https://github.com/user-attachments/assets/a0222bed-bf2b-482a-bca1-ae79f08b9c33" width="500">

De esta forma, al momento de que una herramienta con una tarjeta RFID se encuentre cerca de algún lector de una estación de trabajo, ésta capturará la información de la herramienta y enviará una payload con la información del puesto de trabajo donde fue escaneada la tarjeta, el id de la tarjeta (y por tanto el de la herramienta) junto con el estado de la forma mostrada en la imagen.
![image](https://github.com/user-attachments/assets/9a1984e3-5f85-45e4-878b-d83be73a5184)
.
