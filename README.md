# Supervisión de Paramentos Verticales (SPV)

**Sistemas Basados en Computador (SBC) · Grado en Ingeniería de Computadores**  
ETSI Sistemas Informáticos · Universidad Politécnica de Madrid

## 1. Grupo: SBC25M02
**Espacio de trabajo:** [SharePoint SBC25M02](https://upm365.sharepoint.com/sites/SBC25M02)

| Miembro | Nombre y apellidos |
| --- | --- |
| 1 | Alumno1 |
| 2 | Alumno2 |
| 3 | Alumno3 |
| 4 | Alumno4 |

## 2. Objetivo del proyecto

Desarrollar una red de nodos de monitorización ambiental que permita estudiar el efecto de los bosques urbanos sobre los edificios. Los dispositivos se podrían instalar en interiores y exteriores, a diferentes alturas y orientaciones, para medir temperatura, humedad, calidad del aire (indicador de CO₂), luminosidad y ruido.

## 3. Prototipo final

![Montaje real del prototipo sobre protoboard](docs/img/prototipo.jpg)

*Incluir la fotografía que mejor ilustre el proyecto.*

## 4. Lista de componentes (Bill of Materials, BOM)

| Componente / modelo | Fabricante | Ref. fabricante | Cantidad | Función | Proveedor |
| --- | --- | --- | ---: | --- | --- |
| ESP32-WROOM-32 (placa de desarrollo) | Seeit* | ESP32-DEV-30P | 2 | Procesamiento y comunicaciones | [RS 286-3990](https://es.rs-online.com/web/p/kits-de-desarrollo-de-microcontroladores/2863990) |
| Pmod HYGRO (HDC1080) | Digilent | 410-347 | 2 | Temperatura y humedad (I²C) | [RS 136-8072](https://es.rs-online.com/web/p/kits-de-desarrollo-de-sensores/1368072) |
| Pmod AQS (CCS811) | Digilent | 410-386 | 2 | Calidad del aire y CO₂ equivalente (I²C) | [RS 193-2601](https://es.rs-online.com/web/p/kits-de-desarrollo-de-sensores/1932601) |
| Pmod MIC3 | Digilent | 410-312 | 2 | Ruido ambiental (SPI) | [DigiKey](https://www.digikey.es/en/products/detail/digilent-inc/410-312/5246044) |
| Pmod ALS | Digilent | 410-286 | 2 | Luminosidad (SPI) | [RS 134-6463](https://es.rs-online.com/web/p/kits-de-desarrollo-de-sensores/1346463) |
| Protoboard de 830 puntos | RS PRO* | — | 2 | Montaje y conexiones | [RS 144-718](https://es.rs-online.com/web/p/placas-de-prueba/0144718) |
| Cables Dupont macho-macho | RS PRO* | — | 10 | Interconexión | [RS 555-915](https://es.rs-online.com/web/p/cables-de-puente-para-placas-de-pruebas/0555915) |

## 5. Arquitectura del sistema (SysML)

### 5.1. Diagrama de definición de bloques (BDD)

![BDD del sistema](docs/img/sysml-bdd.svg)

El nodo y el gateway especializan un dispositivo SPV común, equipado con ESP32, firmware y cuatro sensores. El prototipo incluye un ejemplar de cada rol.

### 5.2. Diagrama de bloques internos (IBD)

![Interfaces del sistema](docs/img/sysml-ibd.svg)

Topología lógica en estrella sobre ESP-NOW: los nodos intercambian información con el gateway, que conecta con ThingsBoard. Telegram se integra a través de las reglas de ThingsBoard, no directamente con el ESP32.

### 5.3. Arquitectura lógica del firmware

![Módulos del firmware](docs/img/sysml-firmware.svg)

Según la presentación, el ULP realiza lecturas cada 10 segundos y el nodo transmite lotes aproximadamente cada minuto. El búfer RTC almacena hasta 350 lecturas (unos 58 minutos de muestreo sin conexión). El sistema asigna marcas temporales Unix a las lecturas y usa sincronización NTP. Los intervalos y la capacidad del búfer coinciden con la configuración entregada.

### 5.4. Parámetros técnicos del firmware

| Parámetro | Valor configurado | Referencia |
| --- | --- | --- |
| ESP-IDF | 5.5.1 | [dependencies.lock](dependencies.lock) |
| Firmware | 9 | [CMakeLists.txt](CMakeLists.txt) |
| Componentes `wmesh` y `thingsboard` | 0.1.0 | [dependencies.lock](dependencies.lock) |
| Cifrado de red | ChaCha20-Poly1305 | [sdkconfig](sdkconfig) |
| Intervalo de muestreo | 10 s | [sdkconfig](sdkconfig) |
| Intervalo de despertar | 1 min | [sdkconfig](sdkconfig) |
| Búfer de lecturas | 350 | [sdkconfig](sdkconfig) |
| Dirección I²C Pmod AQS | `0x5B` | [sdkconfig](sdkconfig) |
| Dirección I²C Pmod HYGRO | `0x40` | [sdkconfig](sdkconfig) |
| Fragmento OTA | 128 bytes | [sdkconfig](sdkconfig) |
| Particiones OTA | `ota_0`, `ota_1` (1792 KiB cada una) | [partitions.csv](partitions.csv) |

## 6. Diseño electrónico y conexiones

### 6.1. Circuito esquemático

![Esquema de conexiones ESP32 y módulos Pmod](docs/img/esquema.png)

**Herramienta:** Cirkit Designer IDE

El circuito combina dos sensores I²C y dos SPI, alimentados a 3,3 V según el dibujo. Los sensores SPI comparten reloj y línea de datos de salida, con una selección independiente para cada uno.

### 6.2. Pinout de conexiones

| Pin ESP32 | Componente(s) | Pin periférico | Señal / función |
| --- | --- | --- | --- |
| GPIO32 | Pmod AQS, Pmod HYGRO | SCL | I²C: reloj |
| GPIO33 | Pmod AQS, Pmod HYGRO | SDA | I²C: datos |
| GPIO25 | Pmod MIC3, Pmod ALS | SCK | SPI: reloj |
| GPIO26 | Pmod MIC3, Pmod ALS | MISO / SDO | SPI: datos hacia ESP32 |
| GPIO13 | Pmod MIC3 | SS | Selección del micrófono |
| GPIO14 | Pmod ALS | CS | Selección del sensor de luz |
| 3V3 | Todos los Pmod | VCC | Alimentación 3,3 V |
| GND | Todos los Pmod | GND | Masa común |
| GND | Pmod AQS | W/R | Conexión a masa según el esquema |


## 7. Casos de uso y vídeos demostrativos

**🎬 [Vídeo general del proyecto en SharePoint](https://upm365.sharepoint.com/:v:/s/SBC25M02/IQAL5uSFyIjdT7-Fa2EB3m3uAR3wVDE88ADyVxjUgySCy08?e=O1TaAy)**

Aquí se pueden aportar varios vídeos pequeños o uno especificando en qué minuto:segundo está cada caso de uso

| ID | Caso de uso | Acción del usuario o evento | Resultado esperado | Vídeo (MM:SS) | Evidencia visual |
| --- | --- | --- | --- | :---: | --- |
| CU-01 | Configurar un dispositivo | Conectarse al AP y seleccionar nombre y rol | Se guardan los parámetros y se inicia con el rol elegido | 00:45–01:20 | Parcial: formulario de configuración |
| CU-02 | Recoger y enviar telemetría | El nodo realiza lecturas y las envía al gateway | Las lecturas llegan a ThingsBoard con fecha y dispositivo | 01:46–02:19 | Parcial: recepción de telemetrías |
| CU-03 | Consultar datos ambientales | Abrir el panel del nodo | Se visualizan valores actuales e históricos | 01:21–02:07 | Sí: mapas, valores y gráficas |
| CU-04 | Recibir una alerta | Se supera una condición de alarma de calidad del aire | ThingsBoard genera una alarma y Telegram notifica al usuario | 01:21–01:32 | Parcial: panel de alarmas |
| CU-05 | Consultar un nodo por Telegram | Enviar `/info <deviceName>` | El bot devuelve la última telemetría disponible | 02:08–02:19 | Parcial: recepción de telemetrías sin mostrar el comando |
| CU-06 | Actualizar el firmware | Publicar una nueva versión de firmware | El gateway detecta la actualización y la aplica | — | No demostrado en el vídeo |
| CU-07 | Ahorrar energía y almacenar lecturas | El dispositivo entra en deep sleep | El ULP obtiene lecturas y se conservan hasta el siguiente envío | — | No demostrado en el vídeo |

## 8. EVIDENCIAS sobre implementación de los retos de la asignatura

**Sí** significa que la funcionalidad se describe como implementada; **No*** indica que no consta su implementación.

| Funcionalidad | ¿Implementado? | Descripción / evidencia |
| --- | :---: | --- |
| Sensores | Sí | Cuatro módulos; temperatura, humedad, calidad del aire, ruido y luz (CU-02) |
| Actuadores | No* | No figuran actuadores físicos en la BOM |
| Plataforma IoT | Sí | ThingsBoard mediante MQTT (CU-02, CU-03) |
| ↳ Paneles de monitorización de datos | Sí | Paneles por dispositivo e históricos (CU-03) |
| ↳ Alarmas y reglas | Sí | Rule chains, alarmas y notificaciones (CU-04) |
| Punto de acceso para configurar Wi-Fi y/u otros parámetros | Sí | Servidor web, nombre, rol, credenciales Wi-Fi y parámetros de red en NVS (CU-01) |
| Telegram unidireccional | Sí | Envío autónomo de telemetría y alertas (CU-04) |
| Telegram bidireccional | Sí | Comando `/info <deviceName>` y respuesta (CU-05) |
| Bluetooth | No* | No consta utilización; ESP-NOW no es Bluetooth |
| Actualización remota de firmware (OTA) | Sí | Comprobación de versiones desde ThingsBoard; falta evidencia de actualización completa y alcance a nodos (CU-06) |
| Estrategias de ahorro de consumo | Sí | Deep sleep, ULP y envío por lotes (CU-07) |

### 8.0. Trazabilidad de los retos en el código fuente

| Funcionalidad | Implementación documentada | Evidencia |
| --- | --- | --- |
| Sensores | [Inicialización](main/sensors/sensors.c), [ULP](main/sensors/ulp.S), [I²C](main/sensors/i2c.S), [SPI](main/sensors/spi.S) | [Configuración GPIO](sdkconfig), CU-02 |
| Red ESP-NOW | [wmesh](components/wmesh/), [cifrado](components/wmesh/src/encryption.c) | CU-02 |
| IoT | [Cliente MQTT](components/thingsboard/src/connection.c), [telemetría](components/thingsboard/src/gateway_telemetry.c), [gateway](main/nodes/gateway.c) | CU-02, CU-03 |
| Paneles y reglas | Configuración externa ThingsBoard; exportaciones JSON no aportadas | CU-03, CU-04 |
| Access Point | [Provisioning](main/config/provisioning.c), [servidor HTTP](main/webserver/webserver.c), [formulario](fs/web/index.htm), [persistencia](main/config/persistence.c) | CU-01 |
| Telegram uni/bidireccional | Rule chains externas; no se atribuye un archivo Telegram al firmware | CU-04, CU-05 |
| OTA | [Metadatos](components/thingsboard/src/ota.c), [servicio](main/services/ota.c), [Flash](main/ota/ota.c), [particiones](partitions.csv) | CU-06 |
| Bajo consumo | [Nodo](main/nodes/node.c), [gestión ULP](main/sensors/ulp.c), [programa ULP](main/sensors/ulp.S) | CU-07 |

### 8.1. Punto de acceso y configuración

![Interfaz de configuración del punto de acceso](docs/img/configuracion-ap.jpg)

La configuración permite definir los parámetros del sistema y el rol del dispositivo (nodo o gateway). Los parámetros persisten en NVS. Fuente: memoria p. 8 y presentación diap. 5.

### 8.2. Plataforma IoT: paneles y reglas

![Panel de ThingsBoard](docs/img/thingsboard.jpg)

ThingsBoard muestra las lecturas por nodo y su evolución. Las reglas documentadas procesan telemetrías, generan alarmas, calculan medias por ubicación y gestionan comandos de Telegram.

[Ver captura de la cadena de reglas de telemetría y alarmas](docs/img/reglas-alarmas.png).

### 8.3. Telegram

El bot envía telemetría y notificaciones, y admite consultas de la última lectura mediante `/info <deviceName>`.

[Ver captura de una consulta real al bot](docs/img/telegram.jpg).

### 8.4. Actualización remota del firmware (OTA)

Describir cómo se realiza la actualización remota del firmware del dispositivo sin necesidad de conexión física.

| Característica | Implementación |
| --- | --- |
| Plataforma de alojamiento del binario | ThingsBoard / GitHub Releases / servidor HTTP / otra |
| URL o repositorio del firmware | |
| Protocolo de descarga | HTTP / HTTPS / otro |
| Actualización automática periódica | Sí / No |
| Frecuencia u horario de comprobación | Ej. todos los días a las 02:00 |
| Actualización automática por evento | Sí / No. Indicar evento |
| Actualización manual por el usuario | Sí / No |
| Mecanismo de activación manual | Telegram / ThingsBoard / interfaz web / Bluetooth / otro |
| Control de versiones | |

**Política de actualización:**

Describir cuándo, cómo y bajo qué condiciones se inicia una actualización del firmware.
- [Implementación de la actualización OTA](ruta/al/fichero)
- [Vídeo demostrativo de actualización OTA](URL) — MM:SS

### 8.5. Política de ahorro energéticos
El sistema mantiene el procesador principal del ESP32 en modo *deep sleep* durante la mayor parte del tiempo, delegando en el coprocesador ULP la adquisición de datos de los sensores cada 10 segundos. Las lecturas se almacenan en la memoria RTC y, aproximadamente cada minuto, se activa el procesador principal para transmitir los datos acumulados en un único lote (*batch*). De esta forma, se reduce el número de activaciones del procesador y el tiempo de funcionamiento de las comunicaciones inalámbricas, minimizando el consumo energético sin renunciar a la frecuencia de muestreo establecida.


## 9. Limitaciones y aspectos de mejora

| Limitación / mejora | Impacto | Mejora propuesta |
| --- | --- | --- |
| Prototipo de dos dispositivos | No acredita escalabilidad en un campus completo | Ampliar la red y realizar pruebas de cobertura y carga |
| Búfer de 350 lecturas | Capacidad temporal limitada sin conexión | Validar comportamiento ante desconexiones prolongadas y recuperación |
| Montaje sobre protoboard | Falta evidencia de protección para exteriores | Diseñar una envolvente y validar instalación exterior |
| Consumo y autonomía no verificados con metodología | No se puede dimensionar con seguridad la alimentación autónoma | Medir corriente y autonomía del dispositivo completo |
| Calibración no documentada | Exactitud de las magnitudes no establecida | Contrastar sensores con referencias y documentar calibración |

## 10. Coste y dedicación reales

### 10.1. Coste en materiales

| Componente | Cantidad | Origen | Coste unitario real (€) | Importe pagado (€) | Reposición estimada (€) |
| --- | ---: | --- | ---: | ---: | ---: |
| ESP32-WROOM-32 | 2 | Inventario SBC | ND | ND | ND |
| Pmod HYGRO | 2 | Inventario SBC | ND | ND | ND |
| Pmod AQS | 2 | Inventario SBC | ND | ND | ND |
| Pmod MIC3 | 2 | Inventario SBC | ND | ND | ND |
| Pmod ALS | 2 | Inventario SBC | ND | ND | ND |
| Protoboard | 2 | Inventario SBC | ND | ND | ND |
| Cables Dupont | ND | Inventario SBC | ND | ND | ND |
| **Total** | | | | **ND** | **ND** |

ND = no disponible. La memoria indica disponibilidad en el inventario, pero no especifica gasto efectivo ni precios. No se ha supuesto un coste de 0 €.

### 10.2. Horas de trabajo reales (horas-persona)

| Actividad | Alumno1 | Alumno2 | Alumno3 | Alumno4 | Total (h) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Selección de hardware | ND | ND | ND | ND | ND |
| Código de sensores | ND | ND | ND | ND | ND |
| Red mesh | ND | ND | ND | ND | ND |
| Integración y OTA | ND | ND | ND | ND | ND |
| ThingsBoard y Telegram | ND | ND | ND | ND | ND |
| Pruebas, documentación y presentación | ND | ND | ND | ND | ND |
| **Total** | **ND** | **ND** | **ND** | **ND** | **ND** |


## 11. Especificar versiones de software y librería utilizadas
IDE
...
---
