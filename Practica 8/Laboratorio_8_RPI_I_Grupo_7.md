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

<div align="center">

![imag24](img/imag24.png)

*Implementación del nivel de seguridad 0 en el código del ejemplo.*

</div>


### Ejercicio 3
Crea una red RPL con un router de borde y 10 motas de tipo Cooja. Conéctala a tu red local mediante tunslip6. Asegúrate de que no todos los nodos estén al alcance del router de borde (implementa 3 niveles). Comprueba la conectividad con todas las motas y documenta el proceso.

