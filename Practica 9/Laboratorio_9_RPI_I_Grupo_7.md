# Laboratorio de RPI I

Grupo: 7

Integrantes:

- Amirhosein Mozaffari
- Estefania Ruiz
- Sergio Romero Plasencia

Fecha: 20/12/2026

Número de laboratorio: 9

**Tema:** LoRa y LoRaWAN

## Desarrollo de ejercicios

### Ejercicio 1

Conecta el transceptor LoRa al ESP32-C3 DevKit RUST sobre una breadboard siguiendo el pinout indicado en la práctica. Incluye en la memoria una o varias fotos como las del ejemplo.

El montaje se realizó conectando el transceptor HopeRFM95W a la placa mediante SPI y el resto de señales necesarias. El pinout utilizado fue:

| Adafruit 3070 | ESP32-C3 DevKit RUST | Función |
| :--- | :---: | :--- |
| RST | 5 | Reset |
| CS | 6 | SPI SS |
| MOSI | 2 | SPI MOSI |
| MISO | 3 | SPI MISO |
| SCK | 4 | SPI CLK |
| G0 | 0 | DIO0 |
| GND | GND | GND |
| Vin | 3.3 V | Alimentación |
| G1 | 1 | DIO1 |

Antes de preparar el firmware se creó la aplicación y el end device en The Things Network. Se utilizó OTAA, por lo que fue necesario registrar el identificador JoinEUI/AppEUI, generar el DevEUI y generar la AppKey.

<div align="center">

![Registro del gateway. Se muestra el formulario de alta con el Gateway EUI y el plan de frecuencia europeo.](img/WhatsApp%20Image%202026-12-20%20at%2011.17.39.jpeg)

*Registro del gateway en TTN con el Gateway EUI `>0 EE 40 FF FF 29 4C 1F` y el plan de frecuencia para Europa 863-870 MHz.*

</div>

<div align="center">

![Registro de una aplicación en TTN.](img/WhatsApp%20Image%202026-12-20%20at%2011.17.59.jpeg)

*Creación de la aplicación `ucm-iot-hello-world7` en TTN.*

</div>

<div align="center">

![Formulario de creación del end device manual.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.00.jpeg)

*Selección del registro manual del end device y acceso a la aplicación creada.*

</div>

<div align="center">

![Configuración manual del end device.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.02.jpeg)

*Configuración manual de la versión LoRaWAN, la región, el JoinEUI/AppEUI y la frecuencia.*

</div>

<div align="center">

![Generación de los identificadores del end device.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.03.jpeg)

*Introducción de los datos finales del dispositivo antes de generar DevEUI y AppKey.*

</div>

<div align="center">

![Resumen del end device creado.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.05.jpeg)

*Resumen del dispositivo registrado, con las opciones de identificadores y claves disponibles.*

</div>

<div align="center">

![Dashboard de TTN con la aplicación y el end device.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.06.jpeg)

*Dashboard posterior al registro: aparecen la aplicación `hello-world-test-application7` y el end device `ucm-iot-node-7`.*

</div>

### Ejercicio 2

Crea y configura un proyecto con `ttn-esp32` siguiendo los pasos de la práctica. Ejecútalo para que el ESP32 conectado al transceptor y al gateway pueda enviar datos a la aplicación registrada en TTN. Incluye en la memoria las capturas necesarias.

Se creó un proyecto a partir de `examples/hello_world_in_c`. La librería `ttn-esp32` se añadió dentro del directorio `components` del proyecto y se configuraron en `main.c` los identificadores obtenidos en TTN.

Los datos utilizados fueron:

- JoinEUI/AppEUI: `0101010101010101`
- DevEUI: `70B3D57ED007A6DE`
- AppKey: `C043418F80BF4AD32B755832075AEF31`

El proyecto se compiló con ESP-IDF. Durante la preparación fue necesario adaptar la compatibilidad de dependencias al entorno usado, como se muestra en la siguiente evidencia.

<div align="center">

![Código fuente del ejemplo con los datos y comentarios de TTN.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.08.jpeg)

*Código fuente del proyecto antes de asignar las credenciales OTAA definitivas.*

</div>

<div align="center">

![Configuración de los identificadores y pines SPI de LoRa.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.09.jpeg)

*Asignación del DevEUI y de la AppKey, junto con los pines SPI y DIO utilizados por el ESP32-C3.*

</div>

<div align="center">

![Configuración regional y selección del transceptor en el SDK Configuration editor.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.10.jpeg)

*Configuración en menuconfig de la región Europa 863-870 MHz y del transceptor Semtech SX1276/SX1277/SX1278/SX1279.*

</div>

<div align="center">

![Monitor serie con el envío de mensajes y el registro del código.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.12.jpeg)

*Monitor serie durante la ejecución; se observan las operaciones TX_START y TX_COMPLETE y el envío periódico de mensajes.*

</div>

<div align="center">

![Terminal de compilación y carga del proyecto.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.14.jpeg)

*Proyecto preparado para compilar y grabar sobre el ESP32-C3 con el entorno ESP-IDF.*

</div>

<div align="center">

![Página Live data de la aplicación en TTN.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.15.jpeg)

*Dashboard del end device `ucm-iot-node-7`, mostrando la actividad y la recepción de uplinks.*

</div>

Los mensajes generados por el ejemplo contienen originalmente el texto `Hello, world`. En TTN se reciben como datos hexadecimales. Los registros muestran varios uplinks procesados y el intercambio OTAA con el end device.

### Ejercicio 3

Modifica el código para que se envíen mensajes con el payload `{0xAA, 0xBB, 0xCC, 0xDD}` y comprueba en el dashboard que se reciben correctamente.

Se reemplazó el intervalo y el payload de prueba del ejemplo. El nuevo array corresponde exactamente a los cuatro bytes solicitados y se conservó el intervalo periódico de transmisión configurado en el proyecto.

```c
#define TX_INTERVAL 30
static uint8_t ttn_msgData[] = {0xAA, 0xBB, 0xCC, 0xDD};
```

Antes de grabar el firmware modificado se verificó que el dispositivo conservaba las mismas credenciales OTAA y la configuración regional definida en el proyecto.

<div align="center">

![Modificación del código para enviar el payload binario requerido.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.17.jpeg)

*Línea modificada del firmware con `static uint8_t ttn_msgData[] = {0xAA, 0xBB, 0xCC, 0xDD};`.*

</div>

<div align="center">

![TTN mostrando el payload hexadecimal AA BB CC DD.](img/WhatsApp%20Image%202026-12-20%20at%2011.18.18.jpeg)

*Live data de TTN con el payload `AA BB CC DD`, recibido desde el end device `26 0B 43 84`.*

</div>

## Conclusiones

- El montaje permitió comprobar la comunicación entre un ESP32-C3, un transceptor LoRa HopeRFM95W y el gateway LoRaWAN configurado en TTN.
- OTAA permite que el end device realice un join con TTN usando el JoinEUI/AppEUI, el DevEUI y la AppKey registrados.
- La configuración de la región europea y de los pines SPI es necesaria para que la librería `ttn-esp32` utilice correctamente el transceptor.
- El monitor serie confirmó las operaciones de transmisión del firmware.
- La pestaña Live data de TTN confirmó la recepción de los uplinks y permitió comprobar visualmente el payload.
- La prueba final verificó que el nodo transmite los cuatro bytes solicitados (`AA BB CC DD`) en lugar del mensaje textual original.
