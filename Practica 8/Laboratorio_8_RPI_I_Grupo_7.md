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


estefany@estefany-Dell:~$ cd ~/contiki-ng/tools/serial-io
estefany@estefany-Dell:~/contiki-ng/tools/serial-io$ ls
Makefile  serialdump.c  tools-utils.c  tools-utils.h  tunslip6.c
estefany@estefany-Dell:~/contiki-ng/tools/serial-io$ nano tunslip6.c



aaaa::1/64 — Dirección global
fe80::1/64 — Dirección link-local
fe80::6aea:b0b6:c54a:5316/64 — Dirección link-local automática



<div align="center">

![img](img/img1.png)

*Captura del aprovisionamiento del ESP32 mediante SoftAP.*

</div>

<div align="center">

<img src="img/img22.jpg" alt="imgww" width="300" height="650" />

*Pantalla de la aplicación móvil durante el aprovisionamiento mediante SoftAP.*

</div>

<div align="center">

![imagen25](images/imagen25.png)

*Resultado del aprovisionamiento mediante SoftAP.*

</div>



### Ejercicio 2

Mientras haces ping a uno de los nodos, vuelve al simulador Cooja y explica lo que ocurre en la ventana Network. Ajusta la velocidad de simulación a 1X para poder seguir la transmisión en tiempo real.

### Desglose detallado de la captura

* **Paquete seleccionado (Nº 43, `t = 20.959000 s`):**
  * Es un mensaje **ICMPv6 RPL Control (Destination Advertisement Object Acknowledgment - DAO-ACK)** enviado desde el Border Router (`::201:1:1:1`) hacia el nodo 5 (`::205:5:5:5`).
  * Debajo aparece también el **paquete 45 (`t = 21.681000 s`)**, que es el mensaje **DAO** del nodo 3 (`::203:3:3:3`) dirigido hacia `::201:1:1:1` (el que pide exactamente tu guía si quieres seleccionarlo).
* **Evidencia de transmisión multisalto (Capa 2 e IPv6):**
  * En la línea **IEEE 802.15.4 Data**, la trama física va dirigida al nodo 4 (`Src: ...04:00:04, Dst: ...05:00:05`), y en la cabecera IPv6 figura `Hop Limit: 63` junto a `Next Header: Routing Header for IPv6 (43)` (`Routing Header for IPv6 (RPL Source Route)`).
  * Esto demuestra que el paquete viaja hacia abajo por el árbol RPL usando nodos intermedios porque el nodo 5 está fuera del alcance directo del Border Router.
* **Detalles del mensaje DAO-ACK (Panel ICMPv6):**
  * **Tipo y código:** `Type: RPL Control (155)` y `Code: 3 (Destination Advertisement Object Acknowledgment)`.
  * **Secuencia y estado:** `DAO-ACK Sequence: 241` y `Status: 0` (el valor `0` significa aceptación incondicional: el router ha registrado con éxito la ruta hacia el nodo 5 en su tabla de enrutamiento)[cite: 7].

  </div>

<div align="center">

![imag25](img/imag25.png)

*Implementación del nivel de seguridad 0 en el código del ejemplo.*

</div>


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

![imag26](img/imag26.png)

*Implementación del nivel de seguridad 0 en el código del ejemplo.*

</div>

</div>

<div align="center">

![imag27](img/imag27.png)

*Implementación del nivel de seguridad 0 en el código del ejemplo.*

</div>