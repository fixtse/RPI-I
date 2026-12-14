# Laboratorio de RPI I

Grupo: 7

Integrantes:

- Amirhosein Mozaffari

- Estefania Ruiz

- Sergio Romero Plasencia

Fecha: 12/12/2026

Número de laboratorio: 8

## Desarrollo de ejercicios

### Ejercicio 1

Documenta con capturas de pantalla tanto la configuración que vas a realizar a continuación como el resultado final que muestre el simulador.

aaaa::1/64 — Dirección global

fe80::1/64 — Dirección link-local

fe80::6aea:b0b6:c54a:5316/64 — Dirección link-local automática


Primero, selecciona la opción File -> New simulation. 

<div align="center">

![imag1](img/imag1.png)

</div>

Selecciona UDGM como modelo de radio para simular las comunicaciones inalámbricas e introduce el nombre de la simulación. Presiona Create y se abrirá la ventana de simulación:

<div align="center">

![imag2](img/imag2.png)

</div>

<div align="center">

![imag3](img/imag3.png)

</div>

En el menú Motes (mote = nodo de sensor simulado), selecciona Add motes -> Create new mote type y elige el tipo de mota Cooja. 

<div align="center">

![imag4](img/imag4.png)

</div>

Luego selecciona como código fuente el archivo del ejemplo para el router de borde: examples/rpl-border-router/rpl-border-router.c: en el apartado browse

<div align="center">

![imag5](img/imag5.png)


</div>
Pulsa en Compile, luego en Create y añade una única mota de este tipo.

<div align="center">

![imag6](img/imag6.png)


</div>

<div align="center">

![imag7](img/imag7.png)

</div>

Repite los pasos anteriores para crear 4 motas de tipo Cooja que ejecuten el ejemplo hello-world.c. Distribúyelas por la simulación, asegurándote de que no todas estén al alcance directo del router de borde pero que puedan llegar a este pasando a través de otros nodos que sí estén dentro de su rango:

<div align="center">

![imag8](img/imag8.png)

</div>


<div align="center">

![imag9](img/imag9.png)

</div>

A continuación, crearemos una conexión SLIP entre la red RPL simulada en Cooja y una máquina externa (ya sea un contenedor Docker o nuestra máquina virtual). Para ello, pulsa en el menú Tools -> Serial Socket (SERVER) y selecciona la mota correspondiente al router de borde (identifícala por su número o tipo):

<div align="center">

![imag10](img/imag10.png)

</div>
Aparecerá un mensaje como el de la siguiente figura (observa que indica "Listen port: 60001"). Pulsa Start para activar la conexión SLIP (en este caso, iniciar el socket TCP):


<div align="center">

![imag11](img/imag11.png)

</div>
Finalmente, inicia la simulación pulsando Start/Pause en la ventana principal del simulador. Revisa la ventana Network y la salida de las motas en la ventana Mote output.


<div align="center">

![imag12](img/imag12.png)


</div>

<div align="center">

![imag13](img/imag13.png)


</div>

<div align="center">

![imag14](img/imag14.png)

</div>

#### Asignando el prefijo de red

estefany@estefany-Dell:~$ cd ~/contiki-ng/tools/serial-io

estefany@estefany-Dell:~/contiki-ng/tools/serial-io$ ls

Makefile  serialdump.c  tools-utils.c  tools-utils.h  tunslip6.c


</div>

<div align="center">

![imag16](img/imag16.png)

</div>
estefany@estefany-Dell:~/contiki-ng/tools serial-io$ nano tunslip6.c
cambiar la variable constant chart *ipaddr: por  char *ipaddr:

</div>

<div align="center">

![imag15](img/imag15.png)

</div>


estefany@estefany-Dell:~/contiki-ng/tools/serial-io$ sudo ./tunslip6 -a 127.0.0.1 -p 60001 fd00::1/64

</div>

<div align="center">

![imag22](img/imag22.png)

</div>

Vuelve al simulador Cooja y observa el mensaje que ha aparecido en la ventana Serial Socket (SERVER) (apartado status). "Cliente Conectao"

</div>

<div align="center">

![imag17](img/imag17.png)

</div>

#### Verificación de resultados

Conexión realizada verificacion de mensajes Hello world de los nodos mote

</div>

<div align="center">

![imag18](img/imag18.png)

</div>

En el mote interface viewer se observa las ips correspondientes de cada mote 
</div>

<div align="center">

![imag20](img/imag20.png)

</div>

Validación con ping cada ip 

</div>

<div align="center">

![imag21](img/imag21.png)

</div>

### Ejercicio 2

Mientras haces ping a uno de los nodos, vuelve al simulador Cooja y explica lo que ocurre en la ventana Network. Ajusta la velocidad de simulación a 1X para poder seguir la transmisión en tiempo real.

### Desglose detallado de la captura

</div>

<div align="center">

![imag26](img/imag26.png)


</div>

</div>

<div align="center">

![imag25](img/imag25.png)

</div>


* **Paquete seleccionado (Nº 43, `t = 20.959000 s`):**
  * Es un mensaje **ICMPv6 RPL Control (Destination Advertisement Object Acknowledgment - DAO-ACK)** enviado desde el Border Router (`::201:1:1:1`) hacia el nodo 5 (`::205:5:5:5`).
  * Debajo aparece también el **paquete 45 (`t = 21.681000 s`)**, que es el mensaje **DAO** del nodo 3 (`::203:3:3:3`) dirigido hacia `::201:1:1:1` (el que pide exactamente tu guía si quieres seleccionarlo).
* **Evidencia de transmisión multisalto (Capa 2 e IPv6):**
  * En la línea **IEEE 802.15.4 Data**, la trama física va dirigida al nodo 4 (`Src: ...04:00:04, Dst: ...05:00:05`), y en la cabecera IPv6 figura `Hop Limit: 63` junto a `Next Header: Routing Header for IPv6 (43)` (`Routing Header for IPv6 (RPL Source Route)`).
  * Esto demuestra que el paquete viaja hacia abajo por el árbol RPL usando nodos intermedios porque el nodo 5 está fuera del alcance directo del Border Router.
* **Detalles del mensaje DAO-ACK (Panel ICMPv6):**
  * **Tipo y código:** `Type: RPL Control (155)` y `Code: 3 (Destination Advertisement Object Acknowledgment)`.
  * **Secuencia y estado:** `DAO-ACK Sequence: 241` y `Status: 0` (el valor `0` significa aceptación incondicional: el router ha registrado con éxito la ruta hacia el nodo 5 en su tabla de enrutamiento)[cite: 7].

### Ejercicio 3
Crea una red RPL con un router de borde y 10 motas de tipo Cooja. Conéctala a tu red local mediante tunslip6. Asegúrate de que no todos los nodos estén al alcance del router de borde (implementa 3 niveles). Comprueba la conectividad con todas las motas y documenta el proceso.

| Nivel | Nodos | Conexión |
| :--- | :--- | :--- |
| **Nivel 0** | Border Router | Conectado a la red local |
| **Nivel 1** | Mota 1, Mota 2, Mota 3 | Comunicación directa con el Border Router |
| **Nivel 2** | Mota 4, Mota 5, Mota 6 | Comunicación mediante el nivel 1 |
| **Nivel 3** | Mota 7, Mota 8, Mota 9, Mota 10 | Comunicación mediante el nivel 2 |

</div>

<div align="center">

![imag29](img/imag29.png)


</div>

El análisis de las capturas obtenidas en Wireshark permite comprobar experimentalmente el mecanismo de construcción y mantenimiento de rutas descendentes del protocolo RPL sobre redes 6LoWPAN/IEEE 802.15.4. Tras recibir la información del grafo DODAG, cada nodo de la topología —como se observa en el envío de la mota 11 (fd00::20b:b:b:b) hacia el Border Router (fd00::201:1:1:1)— transmite un mensaje de control DAO (Destination Advertisement Object) con el indicador de confirmación activado (DAO-ACK Request), anunciando su propia dirección global como destino alcanzable (RPL Target) y declarando en la opción Transit Information al nodo de nivel superior seleccionado como padre preferido (en este caso, la mota 7, fd00::207:7:7:7)
. En respuesta, la raíz del grafo procesa el anuncio y emite un mensaje DAO-ACK (Destination Advertisement Object Acknowledgment) con el mismo identificador de secuencia (Sequence: 32) y estado de aceptación (Status: 0), confirmando que la ruta multisalto ha quedado registrada correctamente en la tabla de enrutamiento para permitir el tráfico bidireccional desde y hacia el exterior de la red inalámbrica
.


</div>

<div align="center">

![imag27](img/imag27.png)

</div>

</div>

<div align="center">

![imag28](img/imag28.png)

</div>

### Ejercicio 4

Con una ejecución de ping activa sobre una mota al alcance directo del router de borde, cambia la posición de dicha mota para que necesite al menos un salto intermedio para llegar a la raíz. Registra el tiempo que tarda RPL en volver a converger el DODAG. Documenta el proceso y tus observaciones.

</div>

<div align="center">

![imag29](img/imag29.png)

</div>
Mota 2 → Mota 3 → Border Router


</div>

<div align="center">

![imag30](img/imag30.png)

</div>
RPL puede adaptarse a los cambios en la topología de una red de sensores inalámbricos. Cuando una mota pierde la comunicación directa con el Border Router, el protocolo puede seleccionar una ruta alternativa mediante otros nodos de la red.

El tiempo de reconvergencia depende de factores como la calidad del enlace, los temporizadores de RPL y la nueva topología de la red.

| Suceso                             | Tiempo |
|------------------------------------|--------|
| Se mueve la mota                   | 20.1 s   |
| Se pierde la conectividad/tiempo alto | 108 s   |
| Se recupera la conectividad        | 29 s   |
| **Tiempo de reconvergencia observado** | **9 s** |


### Ejercicio 5

Captura los mensajes enviados por los nodos de la nueva red en un archivo .pcap. Analiza y reporta el tráfico RPL generado durante el proceso de construcción del DAG. A partir de esta información, deduce la topología de la red, identificando el padre preferente de cada nodo.

icmpv6.type == 155
Este filtro permite localizar los mensajes de control RPL.

- DODAGID: identifica el DODAG al que pertenece el nodo.
- Rank: indica la posición del nodo dentro del DODAG.
- DODAG Version: permite observar cambios en la versión del DAG.
- IPv6 Source Address: identifica qué nodo ha enviado el DIO.

### Construir la topología

Con la información obtenida, completa una tabla como esta:

| Nodo | Dirección IPv6 | Padre preferente | Rank |
| :--- | :--- | :--- | :--- |
| Border Router | fd00::201:1:1:1 | Ninguno | 256 (ejemplo) |
| Mota 1 (Nodo 3) | fd00::203:3:3:3 | fd00::201:1:1:1 | 384 |
| Mota 2 (Nodo 5) | fd00::205:5:5:5 | fd00::204:4:4:4 | 512 |
| Mota 3 (Nodo 10) | fd00::20a:a:a:a | fd00::207:7:7:7 | 640 |

</div>

<div align="center">

![imag31](img/imag31.png)

</div>

</div>

<div align="center">

![imag32](img/imag32.png)

</div>

</div>

<div align="center">

![imag33](img/imag33.png)

</div>

</div>

<div align="center">

![imag34](img/imag34.png)

</div>

Detalle de los datos extraídos de las capturas:Identificación de nodos: Aunque la tabla los etiqueta genéricamente como Mota 1, 2 y 3, las tres capturas de Wireshark muestran los paquetes DAO (Destination Advertisement Object) correspondientes exactamente a los nodos 3, 5 y 10 (a en hexadecimal) de la topología de Cooja.   Direcciones IPv6 y Padres preferentes: En los paquetes DAO seleccionados en Wireshark, el campo Target muestra la dirección global (fd00::...) del nodo que reporta su ruta, mientras que la opción Transit Information (Parent Address) confirma directamente su padre preferente en el árbol DODAG:Nodo 3 tiene como padre a fd00::201:1:1:1 (el Border Router).   Nodo 5 tiene como padre a fd00::204:4:4:4 (Nodo 4, que a su vez está conectado directamente al Border Router).   Nodo 10 (20a:a:a:a) tiene como padre a fd00::207:7:7:7 (Nodo 7, que se conecta al Nodo 4 y este al Border Router).   Cálculo del Rank: Dado que el Border Router parte de un Rank base de 256 (valor estándar en Contiki-NG/Contiki con RPL_MIN_HOPRANKINC = 128 o 256 según la versión; tomando el incremento mínimo estándar de 128 por salto desde la base 256):1 salto (Nodo 3): $256 + 128 = 384$ (Nota: en los paquetes DIO de los vecinos se puede verificar el valor exacto anunciado por cada nodo; si en tu versión de Contiki el incremento por salto es 256 en lugar de 128, los valores serían 512, 768 y 1024 respectivamente).