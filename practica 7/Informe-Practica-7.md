# Laboratorio de RPI I

Grupo: 7

Integrantes:

- Amirhosein Mozaffari

- Estefania Ruiz

- Sergio Romero Plasencia

Fecha: 06/12/2026

Número de laboratorio: 7

**Tema:** BLE Mesh

## Desarrollo de ejercicios

### Ejercicio 1

#### Configuración de la red

En este ejercicio se configuró una red BLE Mesh con nRF Mesh como provisionador. El control de las luces simuladas se comprobó desde el móvil y desde el pulsador BOOT del nodo cliente.

#### Material y configuración de la red

El montaje se realizó con tres placas y ESP-IDF v6.1. El ESP32 Dev ejecutó el ejemplo `onoff_client` y los ESP32-C3 y ESP32-S3 ejecutaron `onoff_server`. Cada servidor tenía tres elementos, con un modelo Generic OnOff Server por elemento. Los cambios de estado se observaron en los registros serie.

| Nodo | Placa | Dirección unicast primaria | Direcciones de los elementos | Función |
|---|---|---|---|---|
| Luz-C3 | ESP32-C3 | `0x0002` | `0x0002`, `0x0003`, `0x0004` | Tres modelos Generic OnOff Server |
| Luz-S3 | ESP32-S3 | `0x0005` | `0x0005`, `0x0006`, `0x0007` | Tres modelos Generic OnOff Server |
| Interruptor-esp32 | ESP32 Dev | `0x0008` | `0x0008` | Un modelo Generic OnOff Client |

#### Aprovisionamiento y configuración de los modelos

1. En **Network** se añadió cada placa con **Add Node → Identify → Provision**. nRF Mesh asignó la dirección unicast primaria de cada nodo y utilizó la NetKey de índice `0x0000`.
2. Las tres placas aparecían inicialmente como `ESP-BLE-MESH`. Para distinguirlas, se comprobó la dirección unicast en el puerto serie de cada placa y se renombraron los nodos en la aplicación.
3. Se creó la AppKey `OnOff-Lab7` en los ajustes de la red y se añadió a los tres nodos. Con **Bind Key** se vinculó a los seis modelos Generic OnOff Server y al Generic OnOff Client. La NetKey da acceso a la red y la AppKey protege los mensajes de aplicación.
4. Se creó el grupo **Sala de Estar** con la dirección `0xC000` y se suscribieron los seis modelos servidor mediante **Subscribe**. En la pantalla del grupo aparecieron seis luces y un interruptor.

#### Resultados

| Prueba | Origen | Destino | Resultado observado |
|---|---|---|---|
| ON y OFF desde nRF Mesh | Móvil, `0x0001` | Sala de Estar, `0xC000` | Los elementos 0, 1 y 2 de ambos servidores registraron ON y OFF. |
| Dos pulsaciones de BOOT | ESP32 Dev, `0x0008` | Difusión a todos los nodos, `0xFFFF` | Ambos servidores registraron OFF y luego ON en su elemento principal. |

Los registros muestran que los seis modelos recibieron las órdenes destinadas al grupo. Los dos servidores también recibieron las órdenes enviadas desde BOOT a la dirección de difusión.

#### Evidencias

- Configuración y dirección primaria de cada nodo. [ESP32-C3](ejercicio-1/evidencias/esp32c3.txt), [ESP32-S3](ejercicio-1/evidencias/esp32s3.txt) y [ESP32 Dev](ejercicio-1/evidencias/esp32.txt).
- Pulsaciones y recepción de órdenes. [Interruptor](ejercicio-1/evidencias/esp32-control.txt), [servidor ESP32-C3](ejercicio-1/evidencias/esp32c3-control.txt) y [servidor ESP32-S3](ejercicio-1/evidencias/esp32s3-control.txt).

##### Extractos de los registros serie

**Direcciones unicast asignadas**

**ESP32-C3**

```text
I (657) EXAMPLE: net_idx: 0x0000, addr: 0x0002
```

**ESP32-S3**

```text
I (702) EXAMPLE: net_idx: 0x0000, addr: 0x0005
```

**ESP32 Dev**

```text
I (1236) EXAMPLE: net_idx: 0x0000, addr: 0x0008
```

**Pulsaciones de BOOT durante la prueba final**

```text
I (87166) BOARD: tap cb (RELEASE)
I (90406) BOARD: tap cb (RELEASE)
```

**Recepción de órdenes de grupo y de difusión**

**ESP32-C3**

```text
I (74247) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff ON
I (74267) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff ON
I (74297) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff ON
I (79497) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff OFF
I (79517) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff OFF
I (79547) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff OFF
I (87207) EXAMPLE: Recv onoff message (broadcast), element index 0, onoff OFF
I (90457) EXAMPLE: Recv onoff message (broadcast), element index 0, onoff ON
```

**ESP32-S3**

```text
I (74242) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff ON
I (74262) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff ON
I (74282) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff ON
I (79492) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff OFF
I (79512) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff OFF
I (79542) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff OFF
I (87222) EXAMPLE: Recv onoff message (broadcast), element index 0, onoff OFF
I (90492) EXAMPLE: Recv onoff message (broadcast), element index 0, onoff ON
```

##### Capturas de nRF Mesh

<div align="center">

![Figura 1. Pantalla previa al aprovisionamiento del ESP32-S3. Se muestran la dirección `0x0005`, sus tres elementos y la ausencia inicial de AppKey.](ejercicio-1/evidencias/01-aprovisionamiento-s3.jpg)

*Figura 1. Pantalla previa al aprovisionamiento del ESP32-S3. Se muestran la dirección `0x0005`, sus tres elementos y la ausencia inicial de AppKey.*

</div>

<div align="center">

![Figura 2. Grupo Sala de Estar (`0xC000`) recién creado, con cero dispositivos asociados.](ejercicio-1/evidencias/02-grupo-vacio.jpg)

*Figura 2. Grupo Sala de Estar (`0xC000`) recién creado, con cero dispositivos asociados.*

</div>

<div align="center">

![Figura 3. Configuración de Luz-C3. Aparecen los tres modelos Generic OnOff Server y una AppKey añadida al nodo.](ejercicio-1/evidencias/03-modelos-c3.jpg)

*Figura 3. Configuración de Luz-C3. Aparecen los tres modelos Generic OnOff Server y una AppKey añadida al nodo.*

</div>

<div align="center">

![Figura 4. Controles de Sala de Estar bajo la AppKey OnOff-Lab7. Se muestran seis luces y un interruptor.](ejercicio-1/evidencias/04-controles-grupo.jpg)

*Figura 4. Controles de Sala de Estar bajo la AppKey OnOff-Lab7. Se muestran seis luces y un interruptor.*

</div>

<div align="center">

![Figura 5. Vista de grupos tras la configuración. nRF Mesh muestra siete dispositivos asociados a Sala de Estar.](ejercicio-1/evidencias/05-grupo-configurado.jpg)

*Figura 5. Vista de grupos tras la configuración. nRF Mesh muestra siete dispositivos asociados a Sala de Estar.*

</div>

<div align="center">

![Figura 6. Vista Network con los tres nodos identificados por nombre, dirección unicast primaria y número de elementos.](ejercicio-1/evidencias/06-red-aprovisionada.jpg)

*Figura 6. Vista Network con los tres nodos identificados por nombre, dirección unicast primaria y número de elementos.*

</div>

### Ejercicio 2

#### Control OnOff mediante una dirección de grupo

En el ejercicio anterior, BOOT enviaba una orden a todos los nodos. En esta prueba se cambió el destino para comprobar el efecto de quitar y volver a añadir la suscripción de uno de los modelos servidor.

#### Cambio de código

En `example_ble_mesh_send_gen_onoff_set()` se sustituyó el destino `0xFFFF` por la dirección del grupo, `0xC000`. Se conservaron el opcode `ESP_BLE_MESH_MODEL_OP_GEN_ONOFF_SET_UNACK` y el incremento del TID.

```diff
-    common.ctx.addr = 0xFFFF;   /* to all nodes */
+    common.ctx.addr = 0xC000;   /* Sala de Estar */
```

[Cliente modificado](ejercicio-2/onoff_client_esp32/main/main.c)

#### Procedimiento experimental

La prueba se hizo sobre la red del ejercicio 1. Se retiró y se volvió a añadir la suscripción del elemento principal del S3 (`0x0005`, índice 0). Los otros dos elementos del S3 y los tres del C3 conservaron su suscripción como referencia.

| Fase | Configuración del modelo en `0x0005` | Resultado esperado en el S3 |
|---|---|---|
| 1 | Suscrito a `0xC000` | Responden sus elementos 0, 1 y 2. |
| 2 | Desuscrito de `0xC000` | Responden los elementos 1 y 2. El elemento 0 deja de recibir los comandos del grupo. |
| 3 | Resuscrito a `0xC000` | Vuelven a responder los elementos 0, 1 y 2. |

En cada fase se pulsó BOOT dos veces con una pausa entre pulsaciones.

#### Resultados

El cliente se compiló con ESP-IDF v6.1 y se grabó en el ESP32 Dev. Al arrancar, el registro mostró que el nodo recuperó la dirección `0x0008` y la AppKey de índice `0x0000`.

```text
I (1226) EXAMPLE: net_idx: 0x0000, addr: 0x0008
I (1246) EXAMPLE: Restore, net_idx 0x0000, app_idx 0x0000, onoff 0, tid 0x06
I (1266) EXAMPLE: BLE Mesh Node initialized
```

[Registro de grabación y arranque](ejercicio-2/evidencias/esp32-arranque.txt)

Durante la captura se registraron seis pulsaciones de BOOT. En los tres pares, el C3 recibió `OFF` y `ON` en sus tres elementos.

| Fase | Hora local de las pulsaciones | Elementos que recibieron en el C3 | Elementos que recibieron en el S3 |
|---|---|---|---|
| Suscrito | 23:06:42 y 23:06:44 | 0, 1 y 2 | 0, 1 y 2 |
| Desuscrito | 23:08:23 y 23:08:25 | 0, 1 y 2 | 1 y 2 |
| Resuscrito | 23:08:44 y 23:08:47 | 0, 1 y 2 | 0, 1 y 2 |

En la segunda fase, el elemento `0x0005` dejó de recibir las órdenes del grupo, mientras los otros dos elementos del S3 siguieron respondiendo. El registro del S3 muestra el alta de la suscripción a las 23:08:34. En las dos últimas pulsaciones, `0x0005` volvió a recibir `OFF` y `ON`.

##### Extractos del ESP32-S3

**Suscrito**

```text
2026-12-06T23:06:42.091+01:00 I (142282) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff OFF
2026-12-06T23:06:42.116+01:00 I (142312) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff OFF
2026-12-06T23:06:42.138+01:00 I (142332) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff OFF
2026-12-06T23:06:44.592+01:00 I (144782) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff ON
2026-12-06T23:06:44.614+01:00 I (144812) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff ON
2026-12-06T23:06:44.638+01:00 I (144832) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff ON
```

**Desuscrito**

```text
2026-12-06T23:08:23.355+01:00 I (243542) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff OFF
2026-12-06T23:08:23.377+01:00 I (243572) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff OFF
2026-12-06T23:08:25.955+01:00 I (246142) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff ON
2026-12-06T23:08:25.977+01:00 I (246172) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff ON
```

**Resuscrito**

```text
2026-12-06T23:08:44.313+01:00 I (264502) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff OFF
2026-12-06T23:08:44.338+01:00 I (264532) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff OFF
2026-12-06T23:08:44.360+01:00 I (264552) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff OFF
2026-12-06T23:08:47.292+01:00 I (267482) EXAMPLE: Recv onoff message (group 0xc000), element index 0, onoff ON
2026-12-06T23:08:47.315+01:00 I (267512) EXAMPLE: Recv onoff message (group 0xc000), element index 1, onoff ON
2026-12-06T23:08:47.339+01:00 I (267532) EXAMPLE: Recv onoff message (group 0xc000), element index 2, onoff ON
```

**Alta de la suscripción antes de la tercera fase**

```text
2026-12-06T23:08:34.935+01:00 I (255142) EXAMPLE: ESP_BLE_MESH_MODEL_OP_MODEL_SUB_ADD
2026-12-06T23:08:34.944+01:00 I (255142) EXAMPLE: elem_addr 0x0005, sub_addr 0xc000, cid 0xffff, mod_id 0x1000
```

##### Registros completos

- [Pulsaciones del ESP32 Dev](ejercicio-2/evidencias/esp32-grupo.txt)
- [Recepción en el ESP32-C3](ejercicio-2/evidencias/esp32c3-grupo.txt)
- [Recepción y alta de la suscripción en el ESP32-S3](ejercicio-2/evidencias/esp32s3-grupo.txt)

### Ejercicio 3

#### Funcionamiento del modelo Sensor

Para la red Sensor se cargó `sensor_client` en el ESP32 Dev, que hizo también de provisionador. El C3 y el S3 ejecutaron `sensor_server`. Se utilizó una partición NVS separada en `0x190000` para conservar la configuración OnOff.

#### Destino de las peticiones

En el código del cliente, `prov_complete()` guarda en `server_address` la dirección primaria que acaba de asignar. En cada pulsación, `example_ble_mesh_send_sensor_message()` busca el nodo por esa dirección y construye una petición unicast. Por tanto, las consultas se dirigen al último servidor aprovisionado.

[Cliente Sensor](ejercicio-3/sensor_client_esp32/main/main.c) · [Secuencia de BOOT](ejercicio-3/sensor_client_esp32/main/board.c)

#### Operaciones y respuestas del ejemplo

| Pulsación | Petición | Respuesta del ejemplo |
|---|---|---|
| 1 | Sensor Descriptor Get | Sensor Descriptor Status con los descriptores de las propiedades `0x0056` y `0x005B`. |
| 2 | Sensor Cadence Get | Sensor Cadence Status con el identificador de propiedad. El ejemplo devuelve el campo de cadencia vacío. |
| 3 | Sensor Settings Get | Sensor Settings Status con el identificador de propiedad y la lista de ajustes vacía. |
| 4 | Sensor Get | Sensor Status con los datos codificados de temperatura interior (`0x0056`) y exterior (`0x005B`). |
| 5 | Sensor Series Get | Sensor Series Status con el identificador de propiedad y sin valores de serie. |

La secuencia se reinicia al terminar la quinta operación. El servidor usa valores de temperatura preinicializados.

[Servidor Sensor](ejercicio-3/sensor_server_esp32c3/main/main.c)

#### Resultados experimentales

Se puso en marcha primero el C3 y después el S3. El ESP32 Dev los aprovisionó y configuró automáticamente. Cada servidor tenía un elemento.

| Orden | Servidor | Dirección unicast en la red Sensor |
|---|---|---|
| 1 | ESP32-C3 | `0x0005` |
| 2 | ESP32-S3 | `0x0006` |

```text
2026-12-06T23:12:37.397+01:00 I (3151) EXAMPLE: node_index 0, primary_addr 0x0005, element_num 1, net_idx 0x000
2026-12-06T23:12:38.165+01:00 W (3921) EXAMPLE: Provision and config successfully
2026-12-06T23:13:07.305+01:00 I (33061) EXAMPLE: node_index 1, primary_addr 0x0006, element_num 1, net_idx 0x000
2026-12-06T23:13:08.243+01:00 W (34001) EXAMPLE: Provision and config successfully
```

Se realizaron cinco pulsaciones y se obtuvo una respuesta por cada consulta. Las peticiones salieron del cliente `0x0001` hacia el S3 (`0x0006`), el último servidor aprovisionado. El C3 no registró peticiones Sensor durante la captura.

| Pulsación | Respuesta recibida | Opcode | Datos observados |
|---|---|---|---|
| 1 | Sensor Descriptor Status | `0x0051` | Dos descriptores de ocho bytes. Sus Property IDs son `0x0056` y `0x005B`. |
| 2 | Sensor Cadence Status | `0x0057` | Property ID `0x0056`, sin datos de cadencia. |
| 3 | Sensor Settings Status | `0x0058` | Property ID `0x0056`, con lista de ajustes vacía. |
| 4 | Sensor Status | `0x0052` | Carga útil `c0 0a 28 60 0b 3c`, con un byte de temperatura por propiedad. |
| 5 | Sensor Series Status | `0x0054` | Property ID `0x0056`, sin valores de serie. |

En Sensor Data, `0x28` equivale a 40 pasos de 0,5 °C para la propiedad interior `0x0056`, es decir, **20 °C**. Para la propiedad exterior `0x005B`, `0x3C` equivale a 60 pasos, es decir, **30 °C**. Los dos valores coinciden con los que inicializa el servidor.

##### Extractos de los registros serie

**Peticiones registradas por el ESP32-S3**

```text
I (29339) EXAMPLE: Sensor server, event 1, src 0x0001, dst 0x0006, model_id 0x1100
I (29339) EXAMPLE: ESP_BLE_MESH_MODEL_OP_SENSOR_DESCRIPTOR_GET
I (32289) EXAMPLE: Sensor server, event 1, src 0x0001, dst 0x0006, model_id 0x1101
I (32289) EXAMPLE: ESP_BLE_MESH_MODEL_OP_SENSOR_CADENCE_GET
I (36839) EXAMPLE: Sensor server, event 1, src 0x0001, dst 0x0006, model_id 0x1101
I (36839) EXAMPLE: ESP_BLE_MESH_MODEL_OP_SENSOR_SETTINGS_GET
I (44639) EXAMPLE: Sensor server, event 1, src 0x0001, dst 0x0006, model_id 0x1100
I (44639) EXAMPLE: ESP_BLE_MESH_MODEL_OP_SENSOR_GET
I (51629) EXAMPLE: Sensor server, event 1, src 0x0001, dst 0x0006, model_id 0x1100
I (51629) EXAMPLE: ESP_BLE_MESH_MODEL_OP_SENSOR_SERIES_GET
```

**Respuestas registradas por el ESP32 Dev**

```text
I (59351) EXAMPLE: Sensor Descriptor Status, opcode 0x0051
I (59351) Sensor Descriptor: 56 00 00 00 00 00 00 00 5b 00 00 00 00 00 00 00
I (62201) EXAMPLE: Sensor Cadence Status, opcode 0x0057, Sensor Property ID 0x0056
I (66751) EXAMPLE: Sensor Settings Status, opcode 0x0058, Sensor Property ID 0x0056
I (74591) EXAMPLE: Sensor Status, opcode 0x0052
I (74591) Sensor Data: c0 0a 28 60 0b 3c
I (74591) EXAMPLE: Format A, length 0x00, Sensor Property ID 0x0056
I (74591) Sensor Data: 28
I (74591) EXAMPLE: Format A, length 0x00, Sensor Property ID 0x005b
I (74601) Sensor Data: 3c
I (81571) EXAMPLE: Sensor Series Status, opcode 0x0054, Sensor Property ID 0x0056
```

[Registro del cliente](ejercicio-3/evidencias/esp32-sensor.txt) · [Registro del C3](ejercicio-3/evidencias/esp32c3-sensor.txt) · [Registro del S3](ejercicio-3/evidencias/esp32s3-sensor.txt)

### Ejercicio 4

#### Consulta secuencial de los servidores Sensor

En este ejercicio se modificó el cliente para consultar Sensor Data de un servidor por pulsación y recorrer los servidores en orden de aprovisionamiento.

#### Implementación

El cliente guarda las direcciones primarias en orden de aprovisionamiento. Cada servidor queda disponible para las consultas cuando termina la vinculación de la AppKey a sus modelos Sensor.

El callback de BOOT envía `ESP_BLE_MESH_MODEL_OP_SENSOR_GET` con destino unicast al siguiente servidor disponible. Como la petición no especifica un Property ID, el servidor devuelve las dos temperaturas. El turno avanza cuando la pila acepta el envío. Si la respuesta expira, se registra el evento y la siguiente pulsación consulta al servidor siguiente.

[Selección y envío en el cliente](ejercicio-4/sensor_client_esp32/main/main.c) · [Callback de BOOT](ejercicio-4/sensor_client_esp32/main/board.c)

#### Prueba

Se reutilizaron los servidores del ejercicio 3. Se reinició el cliente y se arrancó primero el C3 y después el S3 para fijar el orden de aprovisionamiento. Con cuatro pulsaciones se comprobó si la secuencia volvía al primero.

#### Resultados

El ESP32 Dev aprovisionó primero al C3 (`0x0005`) y después al S3 (`0x0006`). En la captura se observa un Sensor Get y un Sensor Status por pulsación.

| Pulsación | Destino de Sensor Get | Origen de Sensor Status | Interior | Exterior |
|---|---|---|---|---|
| 1 | C3 (`0x0005`) | `0x0005` | 20 °C | 30 °C |
| 2 | S3 (`0x0006`) | `0x0006` | 20 °C | 30 °C |
| 3 | C3 (`0x0005`) | `0x0005` | 20 °C | 30 °C |
| 4 | S3 (`0x0006`) | `0x0006` | 20 °C | 30 °C |

En la tercera pulsación, el cliente volvió a consultar al C3. Las dos placas devolvieron los mismos valores preinicializados del ejemplo. La dirección de origen permite distinguir las respuestas de cada servidor.

##### Extracto del registro serie

```text
I (9441) EXAMPLE: Sensor server ready: 0x0005
I (18651) EXAMPLE: Sensor server ready: 0x0006
I (79081) EXAMPLE: Sensor Get sent to 0x0005
I (79151) EXAMPLE: Sensor client, event 0, addr 0x0005
I (79151) EXAMPLE: Sensor Status, opcode 0x0052
I (79151) Sensor Data: c0 0a 28 60 0b 3c
I (82831) EXAMPLE: Sensor Get sent to 0x0006
I (82911) EXAMPLE: Sensor client, event 0, addr 0x0006
I (82911) EXAMPLE: Sensor Status, opcode 0x0052
I (82911) Sensor Data: c0 0a 28 60 0b 3c
I (87731) EXAMPLE: Sensor Get sent to 0x0005
I (87761) EXAMPLE: Sensor client, event 0, addr 0x0005
I (87761) EXAMPLE: Sensor Status, opcode 0x0052
I (87761) Sensor Data: c0 0a 28 60 0b 3c
I (91831) EXAMPLE: Sensor Get sent to 0x0006
I (91881) EXAMPLE: Sensor client, event 0, addr 0x0006
I (91881) EXAMPLE: Sensor Status, opcode 0x0052
I (91881) Sensor Data: c0 0a 28 60 0b 3c
```

[Registro completo del ESP32 Dev](ejercicio-4/evidencias/esp32-sensor.txt)

### Ejercicio 5

#### Filtro de aprovisionamiento por UUID

Sobre el cliente del ejercicio 4 se añadió una lista de autorización por Device UUID para limitar el aprovisionamiento automático.

#### Implementación

Se conservó el filtro de prefijo `32 10` de ESP-BLE-MESH para que ambos anuncios llegaran a `recv_unprov_adv_pkt()`. En ese callback, `is_authorized_uuid()` compara los 16 bytes del anuncio con cada entrada de la lista mediante `memcmp()`. Cuando hay una coincidencia, se llama a `esp_ble_mesh_provisioner_add_unprov_dev()` con `ADD_DEV_START_PROV_NOW_FLAG`. En caso contrario, se registra el rechazo y finaliza el callback.

| Placa | Device UUID detectado | Configuración de prueba |
|---|---|---|
| ESP32-C3 | `32 10 34 85 18 02 97 86 00 00 00 00 00 00 00 00` | Autorizado |
| ESP32-S3 | `32 10 80 B5 4E DB CE 32 00 00 00 00 00 00 00 00` | Fuera de la lista |

```c
if (!is_authorized_uuid(dev_uuid)) {
    ESP_LOG_BUFFER_HEX("Rejected UUID", dev_uuid, ESP_BLE_MESH_OCTET16_LEN);
    return;
}
```

[Implementación del provisionador](ejercicio-5/sensor_client_esp32/main/main.c)

#### Prueba y resultados

Se cargó el cliente modificado en el ESP32 Dev y se reutilizaron los servidores del ejercicio 3. Se reinició primero el S3 y después el C3 para distinguir ambos resultados en el registro del provisionador.

| Servidor | Observación en el provisionador | Resultado |
|---|---|---|
| ESP32-S3 | El callback registró `Rejected UUID` al recibir su anuncio. | Quedó fuera de la red. |
| ESP32-C3 | El callback registró `Authorized UUID`, abrió el enlace de aprovisionamiento y completó la configuración. | Recibió la dirección unicast `0x0005` y quedó disponible como Sensor Server. |

Los anuncios de ambos servidores pasaron el filtro de prefijo. La comparación del UUID completo solo dio una coincidencia para el C3.

```text
2026-12-06T23:20:57.878+01:00 I (8491) Rejected UUID: 32 10 80 b5 4e db ce 32 00 00 00 00 00 00 00 00
2026-12-06T23:20:59.315+01:00 I (9931) Authorized UUID: 32 10 34 85 18 02 97 86 00 00 00 00 00 00 00 00
2026-12-06T23:21:01.704+01:00 I (12321) EXAMPLE: node_index 0, primary_addr 0x0005, element_num 1, net_idx 0x000
2026-12-06T23:21:02.577+01:00 I (13191) EXAMPLE: Sensor server ready: 0x0005
```

Durante el aprovisionamiento del C3 se recibieron anuncios repetidos del mismo UUID. La pila devolvió `err_code -120` en dos solicitudes adicionales y completó la primera. El registro muestra una sola asignación de dirección.

[Grabación del cliente](ejercicio-5/evidencias/esp32-flash.txt) · [Registro del provisionador](ejercicio-5/evidencias/esp32-sensor.txt)

### Ejercicio 6

#### Actualización de temperaturas mediante FreeRTOS

Se añadió una tarea FreeRTOS para actualizar periódicamente las temperaturas simuladas y se verificó la recepción de las muestras mediante consultas BLE Mesh.

#### Implementación

El servidor modificado se cargó en el C3 y el ESP32 Dev conservó el cliente del ejercicio 5. Las tres consultas se dirigieron al C3, que ya figuraba en la lista de autorización.

La tarea `temperature_task()` se crea con `xTaskCreate()` y usa `vTaskDelayUntil()` para actualizar las dos propiedades cada **2 000 ms**. Los valores se generan mediante `esp_random()` en pasos de **0,5 °C**.

| Propiedad | Property ID | Rango simulado | Rango codificado |
|---|---|---|---|
| Temperatura interior | `0x0056` | 18 a 26 °C | 36 a 52 |
| Temperatura exterior | `0x005B` | 5 a 35 °C | 10 a 70 |

Los dos bytes se actualizan dentro de una sección crítica. En el callback de Sensor Get se copian bajo el mismo bloqueo y se construye el Sensor Status fuera de la sección crítica. Por tanto, cada respuesta contiene una pareja de la misma actualización.

[Código del servidor Sensor](ejercicio-6/sensor_server_esp32c3/main/main.c)

#### Prueba y resultados

##### Periodo de actualización

En el registro serie del C3 se observan seis actualizaciones consecutivas, separadas por **2 000 ms** según el tiempo del servidor. Las temperaturas variaron dentro de los rangos configurados.

```text
I (2641) EXAMPLE: Temperature update: indoor=0x2a outdoor=0x2c
I (4641) EXAMPLE: Temperature update: indoor=0x2d outdoor=0x37
I (6641) EXAMPLE: Temperature update: indoor=0x2e outdoor=0x32
I (8641) EXAMPLE: Temperature update: indoor=0x31 outdoor=0x0f
I (10641) EXAMPLE: Temperature update: indoor=0x29 outdoor=0x3b
I (12641) EXAMPLE: Temperature update: indoor=0x32 outdoor=0x19
```

[Registro del ESP32-C3](ejercicio-6/evidencias/esp32c3-sensor.txt)

##### Consulta BLE Mesh

Se pulsó BOOT tres veces para consultar al C3 (`0x0005`). Se compararon los tres Sensor Status (opcode `0x0052`) con el registro del C3. En cada consulta, la carga útil coincidió byte a byte con la enviada por el servidor y con la última pareja publicada por la tarea.

| Consulta | Hora local | Interior (byte) | Exterior (byte) | Interior | Exterior |
|---|---|---|---|---|---|
| 1 | 23:29:31 | `0x2C` | `0x41` | 22 °C | 32,5 °C |
| 2 | 23:29:35 | `0x2C` | `0x37` | 22 °C | 27,5 °C |
| 3 | 23:29:40 | `0x2B` | `0x35` | 21,5 °C | 26,5 °C |

Cada byte se multiplica por 0,5 °C. La primera y la segunda consulta devolvieron la misma temperatura interior, mientras cambió la exterior. La tercera consulta devolvió una pareja nueva.

```text
C3, actualización | 2026-12-06T23:29:29.884+01:00 I (216641) EXAMPLE: Temperature update: indoor=0x2c outdoor=0x41
C3, respuesta | 2026-12-06T23:29:31.293+01:00 I (218041) Sensor Data: c0 0a 2c 60 0b 41
ESP32 Dev, recepción | 2026-12-06T23:29:31.328+01:00 I (212431) Sensor Data: c0 0a 2c 60 0b 41
C3, actualización | 2026-12-06T23:29:33.884+01:00 I (220641) EXAMPLE: Temperature update: indoor=0x2c outdoor=0x37
C3, respuesta | 2026-12-06T23:29:35.068+01:00 I (221821) Sensor Data: c0 0a 2c 60 0b 37
ESP32 Dev, recepción | 2026-12-06T23:29:35.099+01:00 I (216201) Sensor Data: c0 0a 2c 60 0b 37
C3, actualización | 2026-12-06T23:29:39.884+01:00 I (226641) EXAMPLE: Temperature update: indoor=0x2b outdoor=0x35
C3, respuesta | 2026-12-06T23:29:40.051+01:00 I (226801) Sensor Data: c0 0a 2b 60 0b 35
ESP32 Dev, recepción | 2026-12-06T23:29:40.088+01:00 I (221191) Sensor Data: c0 0a 2b 60 0b 35
```

[Registro del ESP32 Dev](ejercicio-6/evidencias/esp32-sensor.txt)
