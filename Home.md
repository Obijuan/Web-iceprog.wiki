Welcome to the Web-iceprog wiki!

# Log de desarrollo

## Jueves, 29-Abril-2021

Los primero es parender sobre Web-USB y probar ejemplos de código sencillos, a ver si la cosa es viable...

Voy a leer esta documentación:

* [1] https://web.dev/usb/
* [2] https://wicg.github.io/webusb/
* [3] https://www.beyondlogic.org/usbnutshell/usb1.shtml

Para comprobar si el navegador tiene soporte para Web USB podemos hacer esta comprobación en la consola del navegador:

```
> 'usb' in navigator
< true
```

Yo lo estoy probando en Chrome 90.0.4430.85, y lo tiene.  En Firefox 88.0 NO HAY soporte
En Chromium 90.0.4430.93 tampoco... pero creo que es por la vesión que tengo instalada en esta ubuntu, que viene capada. Tengo que instalar el oficial

De momento haré las pruebas con Chrome 90.0

De momento he conseguido que detecte la Alhambra II, y en principio se abre. No tengo claro cómo funciona getDevices Y requestDevice() todavía... pero al menos esto va funcionando

El prototipo está implementado en los ejemplos index.html / test-01.js

Voy a seguir lo que puse en este log:  https://github.com/Obijuan/mynotes/wiki/2019_abril_23:-USB-en-Node.js  
La idea es leer primero el identificador del chip. Para ello iré implementando poco a poco las funciones necesarias....

He hecho un controlTransferOut y no ha dado error... Lo he necesitado para hacer un reset. No sé si ha funcionado, pero al menos no salta una excepción de error... Al imprimir el resultado obtengo esto:

```
USBOutTransferResult {bytesWritten: 0, status: "ok"}
```

Las siguientes funciones a implementar son:

* ftdi_usb_purge_buffers
  * ftdi_usb_purge_rx_buffer
  * ftdi_usb_purge_tx_buffer


## Viernes, 30-Abril-2021 

¡Ya he conseguido leer el primer valor de FTDI!!. Estoy probando la función ftdi_get_latency_timer(). Hay que implementarla con un controlTransferIn... Me ha devuelto un status de ok, y un valor 16 en el buffer!!!!!  ¡¡Estamos leyendo!!! 😀️

Ya está implementada la función ftdi_set_latency_timer().... y la he escrito a 1!! Ha funcionado! Ahora la leer se lee siempre 1

Tenía la latencia puesta a 16!!! (que es lo más lento!!)

He encontrado un problema al implementar la función ftdi_write_data() para enviar 1 byte. La estoy implementando con un device.transferOut, usando el endpoint (IN_EP) pero obtengo este error:

```
test-01.js:244 Uncaught (in promise) DOMException: The specified endpoint is not part of a claimed and selected alternate interface.
```

No tengo claro si es porque estoy usando un Endpoint incorrecto o porque no he llamado a las funciones  

```
await device.selectConfiguration(1);
await device.claimInterface(1);
```

TAmpoco tengo claro qué parámetros usar en las llamadas a esas funciones. Tal cual lo tengo ahora obtendo este error:

```
Uncaught (in promise) DOMException: Unable to claim interface.
```

Tengo que aprender más sobre la función claim, y sobre el USB. Todos los detalles del USB se pueden ver con este comando:

```
lsusb -v -d 0403:6010
```

Voy a ir despejando dudas. Empezamos por la configuración. Aquí se explica en qué consiste: https://www.beyondlogic.org/usbnutshell/usb5.shtml#ConfigurationDescriptors

Indican que típicamente los dispositivos USB tendrán sólo 1 configuración. Pueden tener varias, y en ese caso el software debe serleccionar una. Es la misión de device.selectConfiguration(). El valor a pasar como índice a la llemada `selectConfiguration` está dado por el campo `bConfigurationValue` de esa configuración. El número de total de configuración está en el campo `bNumConfigurations` del descriptor del dispositivo. Todos estos valores se pueden ver con el comando: `lsusb -v -d 0403:6010`

```
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  idVendor           0x0403 Future Technology Devices International, Ltd
  idProduct          0x6010 FT2232C/D/H Dual UART/FIFO IC
  bcdDevice            7.00
  iManufacturer           1 Mareldem
  iProduct                2 Alhambra II v1.0 - P01-004
  iSerial                 0 
  bNumConfigurations      1
```

Vemos que el **número de configuraciones** del FTDI es **1**. 

En su **descriptor de configuración** vemos esto:

```
Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0037
    bNumInterfaces          2
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
```

El campo **bConfigurationValue** es **1**. POR TANTO: la llamada válida para la selección de la configuración es:

```
await device.selectConfiguration(1);
```

Comentando las partes que dan errores, vemos que el comando anterior funciona. No soluciona el bug actual, pero al menos esa parte la tengo clara


SIIIII!!!!! Ya está solucionado!!!!

Efectivamente el driver del USB está siendo usado por otro y por eso sale el error. Al conectar la Alhambra se carga automáticamente el driver del FTDI del kernel. Lo podemos ver con este comando:

```
$ lsmod | grep sio
ftdi_sio               61440  0
usbserial              53248  1 ftdi_sio
```

El ftdi_sio usa el usbserial, y este es el que tiene cogido el USB. Lo que hacemos es eliminar el ftdi_sio con este comando (y automáticamente se elimina el usbserial porque no se está usando)

```
sudo modprobe -r ftdi_sio
```

Ahora ya sí nos funciona el device.claimInterface(0). Esto en realidad es un bug... porque el ftdi-sio no debe usar el interfaz 0...  
Ya veremos cómo lo solucionamos, pero de momento podemos seguir avanzando! ¡Vamos!

La pista sobre el problema la he encontrado aquí:

https://stackoverflow.com/questions/56660333/webusb-will-not-connect-because-another-device-is-using-the-same-interface

Si desconectamos la Alhambra II y la volvemos a conectar, automáticamente se volverán a cargar los drivers

Estoy implementando la lectura del chip-id... pero es muy extraño... leo 0s en las posiciones indicadas... y luego se construye un númro muy extraño. Hay algo que no encaja... Lo que obtengo es:

```
Chipid: -5a0f082f
```
De momento lo dejo y sigo avanzando por otro lado a ver si descubro algo....


## Sábado, 1-Mayo-2021 

Estoy implementando las funciones de bajo nivel para acceder a la Flash.... ¡Y ya se enciende el LED de configuración de la Alhambra! Es la primera confirmación de que el bajo nivel está funcionando: transmisión por USB y acceso a la Flash a través del SPI!! Es un gran hito!!! ¡¡vamooooossss!!

Voy a poner aquí las trazas de la salida en la consola de lo que llevo hasta ahora, para verificar en el futuro:

```
Connect to USB
test-01.js:440 Configuration value: 1
test-01.js:62 Reset: ok
test-01.js:76 Purge RX: ok
test-01.js:90 Purge TX: ok
test-01.js:111 Get Latency: ok -> Bytes: 1, Value: 1
test-01.js:229 Latency: 1
test-01.js:130 Set Latency: ok
test-01.js:147 Set Bitmode: ok -> Written: 2ff
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 8b
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 86
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 0
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 0
test-01.js:247 MPSSE: INIT: OK!
test-01.js:174 Read: ok -> Bytes: 2, Value: 0
test-01.js:180 a: 0
test-01.js:192 Read: ok -> Bytes: 2, Value: 0
test-01.js:198 b: 0
test-01.js:208 Chipid: -5a0f082f
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 81
test-01.js:253 queue length: 0
test-01.js:272 TransferIn: ok -> Bytes: 3
test-01.js:283 QUEUE: [ 0x32 0x60 0x3c ]
test-01.js:288 MPSSE: recv_byte. Read: 32, Buffer size: 2
test-01.js:300 MPSSE: readb_low(): 0x32
test-01.js:340 MPSSE: get_cdone(): false
test-01.js:453 Cdone: low
test-01.js:371 FLASH: release_reset() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 90
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 90, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 1, creset_b: 1
test-01.js:374 FLASH: release_reset() STOP!
test-01.js:461 ---> TEST MODE
test-01.js:462 reset..
test-01.js:380 FLASH: chip_deselect() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 10
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 10, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 1, creset_b: 0
test-01.js:382 FLASH: chip_deselect() STOP!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 81
test-01.js:253 queue length: 2
test-01.js:265 MPSSE: recv_byte. Byte in buffer: 60
test-01.js:300 MPSSE: readb_low(): 0x60
test-01.js:340 MPSSE: get_cdone(): false
test-01.js:467 cdone: low
test-01.js:396 FLASH: Reset. START!
test-01.js:389 FLASH: chip_select() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 0
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 0, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 0, creset_b: 0
test-01.js:391 FLASH: chip_select() STOP!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 33
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 7
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: ff
test-01.js:253 queue length: 1
test-01.js:265 MPSSE: recv_byte. Byte in buffer: 3c
test-01.js:326 MPSSE: xfer_spi_bits. Received: 0x3c
test-01.js:380 FLASH: chip_deselect() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 10
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 10, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 1, creset_b: 0
test-01.js:382 FLASH: chip_deselect() STOP!
test-01.js:389 FLASH: chip_select() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 0
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 0, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 0, creset_b: 0
test-01.js:391 FLASH: chip_select() STOP!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 33
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 1
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: ff
test-01.js:253 queue length: 0
test-01.js:272 TransferIn: ok -> Bytes: 5
test-01.js:283 QUEUE: [ 0x32 0x60 0x3c 0xff 0xff ]
test-01.js:288 MPSSE: recv_byte. Read: 32, Buffer size: 4
test-01.js:326 MPSSE: xfer_spi_bits. Received: 0x32
test-01.js:380 FLASH: chip_deselect() START!
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 80
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 10
test-01.js:218 MPSSE: Send_byte: ok
test-01.js:219   -> Written: 1, Value: 93
test-01.js:310 MPSSE: set_gpio: 10, Dir: 93
test-01.js:361 MPSEE: set_cs_creset: cs_b: 1, creset_b: 0
test-01.js:382 FLASH: chip_deselect() STOP!
test-01.js:403 FLASH: Reset. STOP!
test-01.js:470 ------>OK !!!!! -------
```

¡¡Ya he conseguido leer el identificador del chip de la Flash!!!!! uuueeeeeee

```
flash ID:  0xef 0x40 0x16 0x0
```
Y es el correcto!! 😀️

## Viernes, 19-Sep-2025

Varios años después voy a continuar con este proyecto porque ya parece mucho más accesible. Este proyecto cayó en el olvido por falta de tiempo, y también porque no tenía muy claro si iba a llegar a buen puerto. Era mucho trabajo implementar toda la libftdi y el iceprog. Además cuando me encontré con el problema de tener que desinstalar el módulo del kernel del puerto serie para hacerlo funciona... ummm ya no era posible usarlo en los ordenadores de la Escuela (Sí en casa, pero ya tienes que tener privilegios de root)

Ese problema persiste... pero al parece también funciona desde el navegador en el móvil... sería increible

Así que voy a intentar ponerlo en marcha y dejar en este log los experimentos

Este es el proyecto

https://github.com/trabucayre/openFPGALoader_webUSB

Y esta es una web de prueba:

https://ofl.trabucayre.com/ 

Lo primero que voy a hacer es poner en marcha el openfpgaloader en local, para asegurarme que puedo descargar bitstreams en la Alhambra. Normalmente he usado iceprog, así que primero me quiero familiarizar con openfpgaloader

Esta es la versión que tengo instalada de apio:

```bash
obijuan@JANEL:~$ apio --version
apio, version 0.9.5
obijuan@JANEL:~$
```

El **openFPGALoader** está disponible a través de `apio raw`:

```bash
obijuan@JANEL:~$ apio raw "openFPGALoader -V"
openFPGALoader v0.12.1
obijuan@JANEL:~$
```

Lo primer que voy a buscar es un par de bitstreams de pruebas, que los generaré con Icestudio. Voy a encender dos leds diferentes

Ya tengo los parámetros. Para cargar uno de los bitstream hay que usar este comando:

```bash
apio raw "openFPGALoader -b ice40_generic -f test0.bin"
```

Esto es lo que sucede al realizar la grabación:

```
obijuan@JANEL:~/Develop/Web-iceprog/wiki/openfpgaloader-tests$ apio raw "openFPGALoader -b ice40_generic -f test0.bin"
empty
write to flash
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz   -> real 6.00MHz  
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Wait for CDONE DONE
obijuan@JANEL:~/Develop/Web-iceprog/wiki/openfpgaloader-tests$
```

¡Es muy rápido!

Ahora llega la prueba de fuego... voy a probar desde el navegador...

Lo primero es conectar la Alhambra y comprobar que funciona
Al conectarse se carga automáticamente el módulo del kernel: ftdi_sio
Lo comprobamos:

```bash
obijuan@JANEL:~$ lsmod | grep ftdi*
ftdi_sio               69632  0
usbserial              69632  1 ftdi_sio
obijuan@JANEL:~$ 
```

Ahora lo descargamos y comprobamos que efectivamente no está cargado:

```bash
obijuan@JANEL:~$ sudo modprobe -r ftdi_sio
obijuan@JANEL:~$ lsmod | grep ftdi*
obijuan@JANEL:~$ 
```

Ahora arrancamos Chrome y nos metemos en la web: https://ofl.trabucayre.com/

Este es el pantallazo inicial:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-01-web-ini.png)  

Realizamos las siguientes selecciones:

1. Placa: **ice40_generic**
2. Flash: **Activado**
3. Verify After write: **Activado**
4. Fichero con el bitstream: **test7.bin**
5. Apretar el botón de **Program FPGA**

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-02-web-prog.png)

NO OCURRE NADA

Mirando la consola del Chrome, veo que aparece un error:  

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-03-web-error.png)  

Este es el error:

```
Uncaught (in promise) ReferenceError: cmd is not defined
    at HTMLButtonElement.<anonymous> (main.js:289:4)
(anonymous) @ main.js:289Understand this error
```
Voy a probar la otra opción. Si consigo que funcione luego mira a ver dónde está el error del javascript. Con la opción manual hay que hacer las siguientes selecciones:

1. Línea de comandos: **-b ice40_generic**
2. Bitstream: **test07.bin**
3. Apretar el botón de **Program FPGA**

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-04-web-manual-prog.png)  

Ahora sí hace algo. Aparece otra ventana para seleccionar el USB

1. Seleccionamos la placa Alhambra-II
2. Apretar el botón de Connect

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-05-web-select-usb.png)  

Empieza a hacer cosas... y casi casi llega hasta el final... PERO en el último momento ¡Sale un error!

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-06-web-prog-error.png)  

Esto es todo lo que aparece en el log del html:

```
openFPGALoader -b ice40_generic test7.bin
empty
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%

Done
Writing: [===========                                       ] 21.41%
Writing: [================================================= ] 97.21%
Writing: [==================================================] 100.00%

Done
Error: Atomics.wait cannot be called in this context
```

¡Qué rabia!!! Además la FPGA se queda en un estado raro. Ni siquiera se puede resetear!!

Si se aprieta de nuevo el botón, el proceso se repite, pero con el mismo resultado.
Lo que falta por hacer es que aparezca el mensaje: `Wait for CDONE DONE`

En vez de eso aparece el mensaje de error:

```
Error: Atomics.wait cannot be called in this context
```

Joder... qué putada... justo al final... Voy a buscar información a ver si descubro algo...

En la consola del chrome sale esto:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-07-web-prog-error-console.png)

La versión de chrome que tengo es: Version 140.0.7339.185 (Official Build) (64-bit)

Lo he probado con el móvil... y ¡Ocurre lo mismo!. Las buenas noticias son que desde el chrome del móvil se conecta!!! Las malas noticias es que sale exactamente el mismo error....

Si en el estado ese raro que se queda desconectamos y volvemos a conectar, sí que parece el bitstream arranca!

Confirme que efectivamente el bitstream sí que se graba en la flash. El problema ahora es que al desconectar el cable usb para hacer el reseteo de la placa el usb se queda en un estado raro... Hay que recargar la página, volver a poner las opciones, conectarse de nuevo y descargar

Tengo que revisar este proyecto, porque permite utilizar el openFPGAloader sin usar threads ni memoria compartida, que parece que es lo que está dando los problemas

https://github.com/sylefeb/openFPGALoader-online

Este artículo lo tengo que leer, aunque no usan el openfpgaloader: https://learn.lushaylabs.com/bitstream-to-fpga/

## Sábado, 20-Sep-2025

El roadmpa que voy a seguir es el siguiente:

1. Poner en marcha el proyecto desde 0 en local.  La idea es familiarizarme con todo un poco
2. Simplificar la página... Dejar sólo la infor importante. Dejar sólo un botón con todos los parámetros ya cableados para la Alhambra-II. Así las pruebas son más rápidas...
3. Comprobar si funciona igual que antes, o se ha solucionado el problema. Lo normal es que estemos en el mismo estado
4. Poner en marcha esto: https://github.com/sylefeb/openFPGALoader-online... a ver si así no da el error...

### Punto 1: Puesta en marcha en local

Me conecto a la web del repositorio y sigo las instrucciones:  https://github.com/trabucayre/openFPGALoader_webUSB

Instalamos las dependencias:

```
sudo apt install git cmake python3 python3-certifi xz-utils ccache libtool pkg-config
```

✅OK


Clonamos el repositorio:

```
git clone --recursive https://github.com/trabucayre/openFPGALoader_webUSB
```

Ejecución:
```bash
obijuan@JANEL:~/Develop$ git clone --recursive https://github.com/trabucayre/openFPGALoader_webUSB
Cloning into 'openFPGALoader_webUSB'...
[...]
obijuan@JANEL:~/Develop$
```
✅OK

Construimos el proyecto:

```bash
obijuan@JANEL:~/Develop$ cd openFPGALoader_webUSB/
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$ ./build.sh 
Resolving SDK version '3.1.51' to 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'
[...]
npm notice integrity: sha512-91BjWUQXUb6bb[...]BFKOamX3RMPgg==
npm notice total files: 6
npm notice
yowasp-openfpgaloader-1.0.0-1.79.tgz
~/Develop/openFPGALoader_webUSB
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$
```
✅OK

Ha hecho un huevo de cosas... pero parece que lo importante lo ha instalado en el directorio html

Instalación de más dependencias:

```bash
sudo apt install python3-cryptography
```

Lanzar el servidor:

```bash
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$ cd html/
obijuan@JANEL:~/Develop/openFPGALoader_webUSB/html$ ./run.py 
/home/obijuan/Develop/openFPGALoader_webUSB/html/./run.py:39: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
  datetime.datetime.utcnow()
/home/obijuan/Develop/openFPGALoader_webUSB/html/./run.py:41: DeprecationWarning: datetime.datetime.utcnow() is deprecated and scheduled for removal in a future version. Use timezone-aware objects to represent datetimes in UTC: datetime.datetime.now(datetime.UTC).
  datetime.datetime.utcnow() + datetime.timedelta(days=365)
Server running on https://localhost:4443
Serving files from: /home/obijuan/Develop/openFPGALoader_webUSB/html
```
Me conecto desde chrome: https://localhost:4443/  pero sale un mensaje de problemas de seguridad:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-08-local-error.png)  

Leyendo más abajo dice cómo crear un auto-certificado. Voy a seguir los pasos...ok.. no valen porque son para otro servidor...

OK... hay que instalar el certificado en Chrome. Este certificado está en html/server.crt. Re-arrancamos Chrome y volvemos a ejecutar "run.py". Ahora ya sí que aparece la web sin ningún error de seguridad

OK... como era de esperar ocurre lo mismo. El bitstream se graba, pero se queda congelado al final. Sigue saliendo el mismo error:

```
Error: Atomics.wait cannot be called in this context
```

Pasamos al siguiente hito del roadmap...

### Punto 2: Simplificar la web

Primero copio el directorio html al repo de este proyecto (Web-iceprog), y lo vuelvo a ejecutar para comprobar que todo vaya bien

OK! funciona. Ahora está todo más acotado...
Comenzamos la simplificación...

Listo! Ya la tengo. La manera de trabajar ahora es:

1. Seleccionar el fichero con el Bitstream (Esto todavía no lo he simplificado)
2. Apretar el botón de **Program**

Se abre el bitstream y se comienza a grabar en la FPGA. Este es el resultado, con el error que sale al final de la grabación

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/openfpgaloader-tests/images/openfpgaloader-09-local-simplific.png)  

### Punto 3: Comprobación

Sólo se ha comprobado desde el portátil (no desde el móvil). Se graba el bitstream, pero se produce el mismo error de antes al terminar (y la placa queda en un estado raro)

### Punto 4: Probar proyecto alternativo

Al hacer una búsqueda en google con el error que sale:

```
Error: Atomics.wait cannot be called in this context
```
Aparecen cosas que lo relacionan con los threads

En la documentación de este proyecto justo indican que el openFPGAloader depende de libusb que usa cosas de threads, y por ello compilan openFPGAloder sin el soporte de threads

https://github.com/sylefeb/openFPGALoader-online

Podría ser la solución...

Analizando el código veo que compila lo mismo que el openFPGALoder-webusb, pero añadiendo flags para indicar que NO se usen los pthreads... Como el proyecto original me ha compilado bien, tal vez lo pueda re-compilar pero con estos flags

## Domingo, 21-sep-2025

### Punto 4: Probar proyecto alternativo

Voy a seguir primero el segundo enfoque: recompilar el openFPGALoader-webusb sin threads!

borro todos las carpetas con sufijo -build
Se construyen 4 herramientas: 
* libusb
* libftdi
* zlib
* openfpgaloader

Voy a mirar los flags de compilación para cada una de ellas

* Zlib
  * Flags iniciales: -DCMAKE_C_FLAGS="-fexceptions -pthread"
  * Cambiado a: -DCMAKE_C_FLAGS="-O2 -fexceptions -no-pthread"
* Libusb:
  * Flags iniciales: CFLAGS="-Os -pthread -fexceptions" \
  * Cambiado a: CFLAGS="-O2 -fexceptions -DNO_PTHREAD -no-pthread -Wall" \
  * Añadido: CPPFLAGS="-O2 -fexceptions -DNO_PTHREAD -no-pthread -Wall" \
* Libftdi:
  * Flags iniciales: -DCMAKE_C_FLAGS="-pthread -fexceptions" \
  * Cambiado a: -DCMAKE_C_FLAGS="-O2 -fexceptions -no-pthread" \
* OpenFPGALoader:
  * Flags iniciales: -DCMAKE_CXX_FLAGS="-pthread -fexceptions" \
                     -DCMAKE_EXE_LINKER_FLAGS="-lembind ${EMCC_FLAGS}" \
  * Cambiado a: -DCMAKE_CXX_FLAGS="-fexceptions" \
                -DCMAKE_EXE_LINKER_FLAGS="-O2 -no-pthread -lembind ${EMCC_FLAGS}" \

He hecho un mix de los EMCC_FLAGS de ambos proyectos... veremos a ver...

Vamos a compilar... a ver qué pasa...

```bash
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$ ./build.sh 
Resolving SDK version '3.1.51' to 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'
[...]
npm notice total files: 6
npm notice
yowasp-openfpgaloader-1.0.0-5.79.tgz
~/Develop/openFPGALoader_webUSB
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$
```

Han salido algunos errores, pero se han generado los ficheros `bundle.js` y `openFPGALoader.wasm`

Voy a cambiar el nombre de los ficheros originales (que funcionan, pero con el error de Atomic.wait) para compararlos

ummm me salen exactamente iguales en tamaño, tanto los bundle.js como los .wasm.... algo no me cuadra... Igual borro el directorio completo y lo clono desde cero, pero cambiando el fichero build.sh....

Aplico el diff y joder...  SON IGUALES!! Está claro que algo NO HE HECHO BIEN!!! Así que voy a volver a compilar desde cero....

Al compilar desde cero con el nuevo ./build.sh salen errores... Tengo errores en el build.sh. Creo que son debidos a los comentarios que he puesto en mitad de un comando. Los quito y vuelvo a probar...

Sigue dando error... La zlib se compila correctamente
El problema surge con la libusb....

```bash
In file included from ../../libusb-src/libusb/os/events_posix.c:40:
/home/obijuan/Develop/openFPGALoader_webUSB/emsdk/upstream/emscripten/cache/sysroot/include/emscripten/atomic.h:225:10: error: '__builtin_wasm_memory_atomic_notify' needs target feature atomics
  225 |   return __builtin_wasm_memory_atomic_notify((int*)addr, count);
      |          ^
/home/obijuan/Develop/openFPGALoader_webUSB/emsdk/upstream/emscripten/cache/sysroot/include/emscripten/atomic.h:201:10: error: '__builtin_wasm_memory_atomic_wait32' needs target feature atomics
  201 |   return __builtin_wasm_memory_atomic_wait32((int32_t*)addr, expectedValue, maxWaitNanoseconds);
      |          ^
2 errors generated.
make[1]: *** [Makefile:684: os/events_posix.lo] Error 1
make[1]: *** Waiting for unfinished jobs....
make[1]: Leaving directory '/home/obijuan/Develop/openFPGALoader_webUSB/libusb-build/libusb'
make: *** [Makefile:491: install-recursive] Error 1
make: Leaving directory '/home/obijuan/Develop/openFPGALoader_webUSB/libusb-build'
emmake: error: 'make -C libusb-build install VERBOSE=1 -j8' failed (returned 2)
```

La cosa peta... por el tema este de los putos threads...
Lo único que se me ocurre es compilar el proyecto openFPGALoader completo... para ver si la libusb se compila bien

Es posible solo compilar la libusb con este comando:

```bash
obijuan@JANEL:~/Develop/openFPGALoader_webUSB$ ./build.sh libusb
Resolving SDK version '3.1.51' to 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'
Installing SDK 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'..
Skipped installing node-20.18.0-64bit, already installed.
[...]
make[1]: Leaving directory '/home/obijuan/Develop/openFPGALoader_webUSB/libusb-build/libusb'
make: *** [Makefile:491: install-recursive] Error 1
make: Leaving directory '/home/obijuan/Develop/openFPGALoader_webUSB/libusb-build'
emmake: error: 'make -C libusb-build install VERBOSE=1 -j8' failed (returned 2)
```

Clone el proyecto:

```bash
obijuan@JANEL:~/Develop$ git clone --recursive https://github.com/sylefeb/openFPGALoader-online.git
Cloning into 'openFPGALoader-online'...
remote: Enumerating objects: 49, done.
[...]
Resolving deltas: 100% (5162/5162), done.
Submodule path 'emsdk': checked out 'cbbb7f359a3f0a4bb9f5c59f82168353588bbb7a'
Submodule path 'libftdi-src': checked out 'de9f01ece34d2fe6e842e0250a38f4b16eda2429'
Submodule path 'libusb-src': checked out '7793a8437cc954054e54f9789c961c7c6e9cff7f'
Submodule path 'openFPGALoader-src': checked out 'e53bfeefe36180d45674960a6f710d33e7cf1d06'
Submodule path 'zlib-src': checked out 'ef24c4c7502169f016dcd2a26923dbaf3216748c'
obijuan@JANEL:~/Develop$ 
```

Tal vez tenga que ver con las versiones clonadas...
Seguimos....

```bash
obijuan@JANEL:~/Develop/openFPGALoader-online$ ./build-no-pthread.sh 
+ python -m certifi
+ export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
+ git log -1 --format=%ct
+ export SOURCE_DATE_EPOCH=1741882496
+ dirname ./build-no-pthread.sh
+ cd .
+ EMSDK_VERSION=3.1.51
+ ./emsdk/emsdk install 3.1.51
Resolving SDK version '3.1.51' to 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'
Installing SDK 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'..
Installing tool 'node-20.18.0-64bit'..
[...]
/usr/bin/cmake -E cmake_progress_start /home/obijuan/Develop/openFPGALoader-online/openFPGALoader-build/CMakeFiles 0
make: Leaving directory '/home/obijuan/Develop/openFPGALoader-online/openFPGALoader-build'
+ cp openFPGALoader-build/openFPGALoader.js test_ice40/
+ cp openFPGALoader-build/openFPGALoader.wasm test_ice40/
+ cp openFPGALoader-build/openFPGALoader.js test_ulx3s/
+ cp openFPGALoader-build/openFPGALoader.wasm test_ulx3s/
obijuan@JANEL:~/Develop/openFPGALoader-online$
```

ok... compilar, ha compilado...

La web se ha lanzado correctamente (la del propio proyecto). He tenido que modificar el fichero `server.py`:

```python
#!/usr/bin/env python3
from http.server import HTTPServer, SimpleHTTPRequestHandler
import ssl

httpd = HTTPServer(('localhost', 4443), SimpleHTTPRequestHandler)

ssl_context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ssl_context.load_cert_chain(certfile='./server.crt', keyfile='./server.key')
httpd.socket = ssl_context.wrap_socket(httpd.socket, server_side=True)

print("Serving on https://localhost:4443")
httpd.serve_forever()
```

El servidor lo arranco con: `./server.py`

Como el ejemplo es para la icebreaker, he conectado una icebreak... y HA FUNCIONADO! No sale el error... PERO va muy muy muy lento! Tan lento que yo al principio pensaba que no había funcionado, y casi un minuto después se ha puesto en marcha!!!  

Lo he repetido y efectivamente, ha funcionado, pero super lento!!!! joder!!!!

Voy a intentar recompilar usando el script del otro proyecto, para generar unos ficheros que pueda usar directamente en el otro proyecto a ver qué pasa.... no tengo muchas esperanzas, pero lo tengo que probar....

```bash
obijuan@JANEL:~/Develop/openFPGALoader-online$ ./build.sh 
Resolving SDK version '3.1.51' to 'sdk-releases-4f416d92fbff66ce79901cfc8263768f1b25dd3e-64bit'
[...]
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm error A complete log of this run can be found in: /home/obijuan/.npm/_logs/2025-09-21T11_05_29_514Z-debug-0.log
~/Develop/openFPGALoader-online
cp: cannot stat 'npmjs/gen/bundle.js': No such file or directory
cp: cannot stat 'npmjs/gen/openFPGALoader.wasm': No such file or directory
mkdir: cannot create directory ‘html/spiOverJtag’: No such file or directory
cp: target 'html/spiOverJtag': No such file or directory
cp: target 'html/spiOverJtag': No such file or directory
obijuan@JANEL:~/Develop/openFPGALoader-online$
```

Da un error al compilar OpenFPGALoader...

No saco nada en claro...
Resumiendo lo que ha pasado:

* OpenFPGAloader-online: Funciona con la icebreaker, pero va muy muy muy lento al cargar!!!!
* OpenFPGALoader-webusb: Funciona con la Alhambra (y desde el movil). Se carga muy rápido, pero sale el error y la placa se queda en un estado chungo (y hay que desconectar...)

Respecto a la última vez, se ha avanzado... la cosa no va mal... pero todavía hay muchas cosas que pulir hasta poder utilizarlo con usuario finales

Lo que saco en claro es que desde el webusb ya se pueden grabar bitstreams. Esto ya es posible. Pero sigo con la cosa de que sería genial tenerlo directamente en javascript, para hacer aplicaciones web que puedan volcar la flash, grabarla, etc... En linux tenemos el problemas de los módulos linux, pero de momento se puede convivir con ellos (porque desde el móvil parece que funcionaría)...

Propongo un roadmap como si siguiente:

* Clonar el openFPGAloader
* Ponerlo en marcha con el VSCode, para poder ejecutar instrucciones paso a paso
* Grabar un bitstream paso a paso, para entender bien la arquitectura del openFPGALoader
* Implementar esa arquitectura, paso a paso y poco a poco en Javascript, a través de webusb

He pensado, que antes de eso, voy a hacer aplicaciones web sencillas de acceso a la flash. Lo primero es leer el identificador de la flash, y luego leer posiciones aisladas, mediante interfaz web. Luego hago grabaciones de bytes aislados, o de las unidades mínimas que se puedan grabar... tengo que pensar sobre ello...

## Martes, 20-Enero-2026

Hoy vuelto a ver el estado del proyecto: sigue igual. Se produce exactamente el mismo error... PERO he visto que la grabación sí que se hace. Cuando la placa se queda en un estado raro, se desconecta del USB y al alimentarla ya ejecuta el bitstream correcto

También he visto que si tras la grabación del bitstream se ejecuta el openFPGAloader sin especificar la placa, se genera un error PERO la FPGA se resetea y el bitstream arranca! Es decir, que a muy malas, mientras se soluciona el error se pueden ejecutar a pelo estos dos comandos seguidos y la cosa funcionaría...

Repaso aquí los pasos a seguir:

1. Arrancar Chrome
2. Ir a la web:  https://ofl.trabucayre.com/
3. Conectar la Alhambra al usb
4. Quitar el driver del puerto serie: `sudo modprobe -r ftdi_sio`
5. En **Manual Operation** en la web escribir el comando `-b ice40_generic`
6. Selecciona el bitstream. Por ejemplo Test0 (que enciende el LED en D0)
7. Pinchar en **Program FPGA**
8. Selecciconar la Alhambra II
9. Se programa! Sale el error `Error: Atomics.wait cannot be called in this context`. Y la FPGA se queda en un estado "RARO"
10. En los comandos poner `-r`
11. Pinchar otra vez en **Program FPGA**
12. Ahora sale otro error: `Error: Exited with status 1`. PERO la FPGA se reinicia y el bitstream se caraga. La FPGA Arranca! El LED del D0 se enciende!!!

Ahora ya sí que veo viable hacer una mini-web para cargar bitstreams en la Alhambra-II!!!!! Vaaaamos!!!!! Hay que hacerlo!!!!

## Sabado, 31-Enero-2026

Voy a probar la página web que tengo en local, para si todo funciona bien

Lo primero es instalar el certifiado en Chrome: /home/obijuan/Develop/Web-iceprog/wiki/web-iceprog/server.crt
Luego lanzo el servidor:

```bash
obijuan@JANEL:~/Develop/Web-iceprog/wiki/web-iceprog$ python3 serve.py 
Serving on https://localhost:4443
```

Abrimos el Chromo en esa dirección `https://localhost:4443` y aparece la web simplificada:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-01-31_01-chrome-test.png)  

* Conectamos la alhambra II
* Quitar el driver del puerto serie: `sudo modprobe -r ftdi_sio`
* Abrimos el fichero: test7.bin
* Pinchamos en Open: Aparece la Alhambra II. La abrimos
* Empieza la descarga... PERO VA MUY LENTO!!! debe ser la version sin threads...
* Se queda el LED de configuración encendido...
* Cerramos con close
* Ejecutamos este comando en la consola: `obijuan@JANEL:~$ apio raw "openFPGALoader -b ice40_generic -r"`
```bash
obijuan@JANEL:~$ apio raw "openFPGALoader -b ice40_generic -r"
empty
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz   -> real 6.00MHz  
obijuan@JANEL:~$
```

Se apaga el led de configuración, pero la placa no parece resetearse ni arrancar... Si ahora se hace un reset el bitstream arranca....

Pero... joder... lo que he probado es lo que tenía antes!!! la implementación en Javascript!! Y parece que se ha grabado!!

He llegado a la verificación!!!!

Tras varias pruebas... ya he conseguir grabar el primer bitstream y que se muestre!! Es decir, sin que se quede el led de configuración encendido!!!
Parece que lo que estaba fallando era la ejecución de la verificación... tengo que revisarla! Para estar seguro de que se graba el bitstream correcto... pero... ¡He conseguido grabar un bitstream directamente desde la web! Aunque de momento sólo en local... pero es un gran avance!!!

OK... ya funciona la verificación!! Había que meter una pausa tras la lectura. Si se hacía dos seguidas la cosa no iba bien... Seguro que se puede obtimizar de alguna manera

La verificación parece que no funciona, porque he intentado forzar el fallo pero no se ha detectado el error...

Voy a aprovechar para aprender a depurar desde el vscode el código que se está ejecutando en Chrome...
Confirmo que la verificación NO funciona. Lo que falla es la función de lectura de la flash, que no se está haciendo bien (y devuelve un valor indefinido)

## Domingo, 1-Febrero-2026

Antes de seguir con la verificación y la refactorización del código para realizar la grabación del bitstream, voy ponerlo como página web para comprobar si funciona de esa forma, tanto desde el pc como desde el móvil

Así aprovecho, además, para recordar cómo se convertian los repositorios en páginas estáticas

En la configuración del repo, en la izquierda está la opción **pages**

Listo! Ya está disponible aquí:  https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/
Ahora llega la HORA DE LA VERDAD...

Ha funcionado!!! si señor!!!!! vaaaamos!! Esto es el comienzo!!!   
Tengo que ver cómo hacer una prueba desde el móvil

Ya estoy en la url en chrome en el móvil. He abierto el fichero test0.bin. Al grabar no me detecta la alhambra porque no la tengo conectada todavía. Necesito el cable para conectar dispositivos usb
OK... HA FUNCIONADO!!! Es la puta caña de españa!!! Va un poco lento... pero bueno...  Madre mía... grabando el bitstream directamente desde el móvil... flipo en colores....

Es importante meter algún tipo de feedback, porque no se sabe lo que está haciendo... La segunda vez que he ido a grabar se queda como eternamente... todavía hay mucho que mejorar

Tengo que pensar sobre esto... y reorganizarlo

Las notas iniciales, cuando lo hice desde nodejs, están aquí: https://github.com/Obijuan/mynotes/wiki/2019_abril_23:-USB-en-Node.js

### WebFPGA-01

Empiezo con una primera aplicación web que simplemente detecte si el webusb está soportado o no por el navegador
Lo probamos primero en local con el Firefox. La URL a utilizar es esta:  https://localhost:4443/web-fpga-01/

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-01_01-webfpga-01-firefox.png)  

Y esto es con el Chrome, lanzado desde el VS Code:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-01_02-webfpga-01-chrome.png)  

Para comprobarlo en remoto hay que conectarse a esta URL:  https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/web-fpga-01/

* Firefox: Funciona ok
* Chrome: OK
* Móvil: OK

## Lunes, 2-Febrero-2026

### WebFPGA-02

Vamos con la siguiente versión. Nos vamos a centrar ahora en la apertura del dispositivo USB. Ahora aparece un botón para conectarse a la Alhambra-II, siempre y cuando el navegador soporte webusb

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-02-chrome.png)  

Si la Alhambra-II NO está conectada, al apretar el botón esto es lo que aparece:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-02-chrome-fail.png)  

Pero cuando está conectada la Alhambra-II, lo que tenemos es esto:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-03-chrome-ok.png)  

Aparece la Alhambra-II. Pinchamos en ella y se nos activa el botón de Connect

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-04-chrome-connect.png)  

Pinchamos en el botón de Connect y nos aparecen en la ventana principal los datos de la Alhambra-II. ¡Estamos conectados!

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-05-chrome-connect-ok.png)  

Estar conectado significa que le hemos otorgado permisos al Chrome para intercambiar información con ese dispositivo (y sólo ese)
Si volvemos a pinchar en el botón de **Conectar**, se nos vuelve a abrir la ventana anterior donde aparece la Alhambra pero nos indica que la placaa ya está asociada al navegador previamente (paired). No pasa nada si la volvemos a seleccionar y le damos de nuevo a connect

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-06-chrome-paired.png)  

Si nos conectamos desde Firefox, nos indica que no se soporta el webusb (igual que antes), pero ahora el botón de conexión NO aparece

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-02_02-webfpga-07-firefox.png)  

Esta versión se ha probado en remoto, en las 3 opciones: con Chrome, con Firefox y con el móvil. Todo ha funcionado bien

https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/web-fpga-02/

## Martes, 3-Febrero-2026

### WebFPGA-03

Vamos con el paso 3. Ahora vamos a gestionar las desconexiones de la alhambra

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_01-webfpga-03-chrome.png)  

Conectamos la placa igual que en el paso anterior:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_02-webfpga-03-chrome.png)  

Si ahora desconectamos la placa, se vuelve al estado inicial

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_03-webfpga-03-chrome-disconnect.png)  

He modificado esta version para intentar reconectarse, dado que ya tiene los permisos... pero parece que al desconetar y volver a conectar no se genera ese evento. Hay que volver a conectar normalmente... Tampoco es nada grave...

### WebFPGA-04

En esta versión vamos a abrir el dispositivo, para acceder. Esta es la pantalla inicial:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_03-webfpga-04-chrome-init.png)  

Nos conectamos. Aparece un botón nuevo y un log (que está muy chulo):

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_04-webfpga-04-chrome-ok.png)  

Pinchamos en **Inicializar hardware**. Se abre el dispositivo, pero al intentar acceder se produce el error "Failed to execute 'claimInterface' on 'USBDevice': Unable to claim interface"

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_05-webfpga-04-chrome-error-claim.png)  

Esto es debido al driver serie. En la consola ejecutamos `sudo modprobe -r ftdi_sio` y volvemos a pinchar en **inicializar hardware**

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_06-webfpga-04-chrome-ok.png)  

Ya está listo! Si ahora desconectamos, el botón de inicializar hardware desaparece y vemos un mensaje en la consola

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_07-webfpga-04-chrome-disconnect.png)   

Lo prueba en remoto, tanto con Chrome y con el móvil y funciona perfecto!

https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/web-fpga-04/

### WebFPGA-05

Empezamos la comunicación con el FTDI. Para la programación de la FPGA se usa el SPI que tiene el FTDI. También tiene una interfaz serie asíncrona, pero para programar usamos el SPI. Dentro del FTI, el SPI se llama MPSSE (Motor de protocolo serie síncrono)

Para comunicarnos por USB usamos diferentes comandos. Uno de ellos es *controlTransferOut()* se sirve para enviar comandos de configuración del CHIP: resetearlo, establacer la velocidad, etc...

Estos comandos de configuración los estoy llevando al módulo ftdi.js

Esta versión del programa hacemos un RESET del FTDI:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_08-webfpga-05-chrome.png)  

### WebFPGA-06

En esta version se añade un botón para leer el bitstream. Al conectarnos aparece esto:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_09-webfpga-06-chrome.png)  

Cargamos un bitstream (por ejemplo el test0.bin):

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_10-webfpga-06-chrome-bitstream.png)  

Y ahora le damos a inicializar el hardware:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_11-webfpga-06-chrome-ok.png)  

### WebFPGA-07

Es el momento de configurar el MPSSE (Multi-Protocol Synchronous Serial Engine) del FTDI, que se usa para comunicarse con la FPGA por el SPI
El programa es similar al anterior, pero llamando a un comando más
Lo que dice la IA y lo tengo yo para configurar el SPI es diferente. Pero primero pongo lo de la IA, y luego lo customizo yo

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_12-webfpga-07-chrome.png)  

Tras esta configuración, los pines del FTDI funcionan como sclk, MISO y MOSI

### WebFPGA-08

Preparar la FPGA para recibir el bitstream. Al conectarse aparece esta pantalla:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_13-webfpga-08-chrome.png)  

Pinchamos en Inicializar. Tras la inicializacion aparece un boton nuevo: Preparar

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_14-webfpga-08-chrome.png)  

Lo pinchamos: Vemos en la FPGAj cómo el LED naranja de configuración se enciende durante un tiempo (aunque no parece resetearse el bitstream. Es es porque la IA no ha usado los pines correctos. Esto luego lo modifico)

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-03_15-webfpga-08-chrome.png)  

## Miércoles, 4-Febrero-2026

### WebFPGA-09

En esta version se implementa el botón para la descarga del bitstream. El código generado por la IA casi seguro que no funcionará, pero me servirá de guía para las siguientes pruebas, sobre todo en la parte de la interfaz gráfica

El funcionamiento es como antes. Primero nos conectamos a la placa. Luego pinchamos en el botón de **Inicializar hardware** y después en **Preparar la FPGA**. Esta es la pantalla que aparece. Vemos que sale el nuevo botón para descargar el bitstream

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_01-webfpga-09-chrome.png)  

Si apretamos en la descarga del bitstream, obtenemos un mensaje de error porque no hemos seleccionado el bitstream. Seleccionamos **test0.bin** y pulsamos el botón. Empieza una "descarga" muy rápida y la interfaz queda así:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_02-webfpga-09-chrome-program.png)  

Físicamente en la FPGA no ocurre nada. En realidad la IA no sabe el protocolo de programación de la FPGA, ni los pines que hay entre el FTDI y la Alhambra. Por eso se los "inventa". Pero este programa me sirve de base para ir migrando todas las funciones del FTDI

¡Ya lo entiendo! En realidad, la IA está intentando enviar el bitstream directamente a la FPGA. Sería viable, pero en el caso de la Alhambra-II no se puede. Sólo se tiene acceso a la flash desde el FTDI. NO se puede hacer carga directa en la fpga

### Conexiones entre FTDI, Flash y FPGA

Hay que tener muy claras las conexiones hardware entre el FTDI, la memoria flash y la FPGA para seguir avanzando

Este es el conexionado

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_03-FTDI-FLASH-FPGA-diagram.svg)   

El FTDI siempre hace de MASTER, y sólo puede acceder a la FLASH (No puede acceder a la FPGA. Habría que colocar jumpers en la placa para intercambiar miso y mosi). La FPGA también hace sólo de Máster. Tanto en la configuración como cuando se usa como el acceso a la flash dentro de un periférico nuestro. Sólo hay un master en un momento: Bien la grabación de la flash desde el PC (FTDI es el máster), o bien cuando la FPGA se está configurando (La FPGA es el máster)

La señal SS del SPI está conectada al LED de configuración (amarillo) de la Alhambra II. Por tanto, bien a través del FTDI, o bien directamente a través de la FPGA, podemos acceder a este LED, que es **activo a nivel bajo**

La señal CRESET, que es activa a nivel bajo, nos permite **RESETEAR** la FPGA, y que por tanto se borre su memoria de configuración y se cargue de nuevo desde la flash. Esto lo podemos hacer por software desde el FTDI!

El Bit CDONE nos indica el estado de la FPGA. Cuando CDONE=1, significa que la FPGA está **LISTA**. Es decir, que se ha configurado correctamente!. Mientras esté a nivel bajo (0), significa que NO está configurada

Parece que tiene sentido empezar a trabajar con WEBFPGA con las señales individuales. Esto es algo que se puede comprobar si funciona bien, y que nos sirve para luego tener herramientas WEB de monitorio/control de la FPGA (u otros dispositivos que usen FTDI)

Tendría mucho sentido hacer una app web hola mundo que simplemente realice un RESET de la FPGA. Pero hacerla bien. Gestionando todos los casos de posibles fallos del USB, el driver sio en linux, etc... Y que por supuesto funcione perfectamente desde el móvil!

Creo que voy a ir en esa línea, para tener una base sólida de webFPGA

### Alhambra-WEBTools

Vamos a empezar las WEBTools para la Alhambra-II. La primera aplicación simplemente permite conectar/desconectarse y hacer un RESET

https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/webFPGA-reset/

Una vez establecidad la conexión, esta es la pinta que tiene la aplicación:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_04-webfpga-reset-10.png)  

En Linux, al conectarse, si está cargado el driver sale este mensaje de error

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_05-webfpga-reset-driver-error.png)  

Lo bueno es que se ofrece el comando para solucionarlo. Se copy y pega en la consola, y ya nos podemos conectar

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-04_06-webfpga-reset-ok.png)  

Pinchamos en el botón de RESET FPGA, y ¡Funciona!

También funciona en el móvil.... pero la interfaz sale un pelín pequeña

## Jueves, 5-Febrero-2026

### Alhambra-WEBTools

Ya está la nueva versión, que incluye una consola donde se muestran los mensajes de lo que ocurre. Esta consola se puede abrir y cerrar

 ![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-05_01-Alhambra-WEBTools-log-on.png)  

Esta mini-consola se puede ocultar:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-05_02-Alhambra-WEBTools-log-close.png)  

He añadido un botón para limpiar la consola:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-05_03-Alhambra-WEBTools-log-clear.png)  

## Viernes, 6-Febrero-2026

### Alhambra-WEBTools

Ya tengo una versión que cierra el bucle. Realiza un reset al apretar el pulsador. Se espera unos 200ms y se lee el pin cdone para comprobar si la FPGA ya se ha configurado

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-06_01-Alhambra-WEBTools-cdone.png)  

Comprobado que funciona con el Chrome en remoto y el móvil!!!! Vaaaamos!!!!!

Estoy intentando leer el identificador de la flash con el código nuevo, pero NO lo consigo... sin embargo, con el código antiguio sí que se lee. Estoy haciendo algo mal y no lo logro detectar. El programa que funciona bien es test-01.js. Así que voy a dejar en test-02.js solo lo necesario para leer el flash id, y eliminar el resto

## Viernes, 6-Febrero-2026

### Alhambra-WEBTools

Ya lo tengo solucionado. La aplicación ya lee perfectamente el identificador de la flash, y lo muestra en la consola

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-07_01-Alhambra-WEBTools-flash-id.png)  

En el móvil funciona perféctamente!!. En la siguiente versión voy a hacer que este identificador se muestre en la interfaz gráfca, y no sólo en la consola

Listo! Al apretar el botón aparece la información encima del botón

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-07_02-Alhambra-WEBTools-flash-id.png)  

Esta es la URL: https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/webFPGA-reset/index.html

Si desconectamos se dejan de mostrar toda la información, salvo el botón de conectar.

Funciona perfectamente en el móvil!!

## Domingo, 8-Febrero-2026

El siguiente paso es la lectura de un byte de la memoria flash. La memoria flash ya la manejamos desde la FPGA, y tenemos los comandos controlados. Toda la información está en este cuaderno técnico: [CT.15: Memoria flash SPI](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI)  

En concreto nos interesa el apartado [Primeros 8 bytes del bitstream](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI#primeros-8-bytes-del-bitstream)

Esos son los bytes de prueba que vamos a leer, que siempre son los mismos. Así comprobamos que la lectura es correcta

El comando a utilizar es READ (0x03) Seguido de los 3 bytes con la dirección (en big-endian) y un dummy byte para la lectura del byte

Listo!!!! Funciona!!! Por defecto se ha cableado la dirección 0x000004 de donde se debe leer el byte 0x7E

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-08_01-Alhambra-WEBTools-flash-read8.png)  

En el móvil funciona también de lujo!!!!

En esta siguiente version he añadido la visualizacion gráfica, y la introducción de la dirección mediante teclado. Funciona perfecto tanto en móvil como en navegador:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-08_02-Alhambra-WEBTools-flash-read8-addr.png)  

Sigo con la IA a tope, añadiendo cosas de interfaz. Ahora he puesto unos botones de autoincremento de la dirección. Ahora es mucho más fácil navegar por la memoria y ver valores

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-08_03-Alhambra-WEBTools-flash-read8-arrows.png)  

Funciona perfecto también en el móvil!!!!! Vaaaamos!!!!

URL: https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/webFPGA-reset/index.html

## Lunes, 9-Febrero-2026

## WebFPGA-tools

Comenzamos una nueva línea, a partir de la anterior. La anterior se deja para hacer pruebas y mostrarlo por redes sociales. Esta nueva es la versión de "development", encaminada a la grabación de datos y finalmente de bitstreams!

Empezamos con una vista de volcado hexadecimal de los bytes de la flash, a partir de la dirección actual

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-09_01-webFPGA-tools-hexdump.png)  

Esta es la URL:

https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/webFPGA-tools/index.html

Funciona perfectamente en el móvil y en Chrome

### Borrado de la flash

Es el momento de probar el borrado de la flash. Es la operación necesaria para poder grabarla (hay que dejar todos los bits a 1). El borrado se hace en bloques de 64KB

Ya tengo una primera versión, PERO no se borra el bloque. Estoy intentando borrar el bloque 0x040000, que contiene un patrón conocido. Sin embargo no se borra nada. Tampoco se produce ningún error. Lo he repasado varias veces, pero no encuentro el problema. Tiene que ser algo chorra...

Así que voy a seguir el enfoque de modifcar test-01.js (que sí funciona), adaptándolo a la nueva biblioteca ftdi... Primero voy a migrar lo previo a la grabación del bitstream, y luego iré migrando la parte del borrado, a ver si encuentro el error...

## Lunes, 10-Febrero-2026

### WebFPGA-tools

#### Borrado de la flash

Sigo avanzando con test-03.js. El log que sale es:

```bash
USB abierto
✅ MPSSE: INIT: OK!
✅FLASH-ID:  0xef 0x40 0x16 0x0
Cdone: low
🚧 DEBUG 🚧
✅FLASH-ID: flash ID:  0xef 0x40 0x16 0x0
FLASH: Power Down. START!
FLASH: Power Down. STOP!
-----> FUNCTION LOAD-BITSTREAM ---
Length: 135100
reset..
cdone: low
**************************** TEST1 *******
✅FLASH-ID: flash ID:  0xef 0x40 0x16 0x0
Length: 135100
✅Erase
cdone: low
**************************** TEST2 *******
✅FLASH-ID: flash ID:  0xef 0x40 0x16 0x0
Total 256 bytes blocks: 527
0
50
100
150
200
250
300
350
400
450
500
✅Program
reading.. for verification!!!!!!!!!!!!!!
✅Verify: OK!
cdone: low
**************************** TEST4 *******
✅FLASH-ID: flash ID:  0x0 0x0 0x0 0x0
Hay que hacer reset!
Llamando a Power down...
FLASH: Power Down. START!
FLASH: Power Down. STOP!
Llega bien aquí tras power_down....
cdone: low
Bye.

```
Sigo sustituyendo las funciones actuales por las nuevas, manteniendo el mismo log de salida
La impresión de 🚧 DEBUG 🚧 indica el estado por donva va la migración

## WebFPGA-tools

### Borrado de la flash

Sigo modificando el test-03.js. Ya he llegado a la parte de borrado, y tengo implementadas las funciones de borrado que lo hacen perfecto!
Las he metido en la aplicación y ¡Ya se borra la FLASH!!! vaaaaamos!!!

Para realizar pruebas necesito guardar datos temporales en la dirección 0x040000, y luego comprobar que efectivamente se borran. Voy a seguir el enfoque de la sección [Acceso a la FLASH desde el PC](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.15:-Memoria-flash-SPI#acceso-a-la-flash-desde-el-pc)  

Primero guardamos 8 bytes en la flash, a partir de la dirección 0x04_00_00, que están en el fichero testFlash.bin:

```bash
obijuan@JANEL:~/Develop/Web-iceprog/wiki/web-iceprog/webFPGA-tools$ apio raw "iceprog -o 0x040000 testFlash.bin"
init..
cdone: high
reset..
cdone: low
flash ID: 0xEF 0x40 0x16 0x00
file size: 8
erase 64kB sector at 0x040000..
programming..
done.                 
reading..
VERIFY OK             
cdone: high
Bye.
```

Abrimos la aplicación y comprobamos que efectivamente los bytes están ahí:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-11_01-webFPGA-tools-erase-1.png)  

Ahora pulsamos en el botón de Borrar y automáticamente se actualiza la visualización. Ahora vemos que efectivamente todo está a `FF` (que significa borrado)

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-11_01-webFPGA-tools-erase-2.png)  

¡¡FUNCIONA!!!

Voy a probarlo en remoto y con el móvil.... Comprobado! Funciona perfecto!

Lo he modificado para realizar el borrado en la dirección indicada en el cajetin de lectura. He usado la dirección 0x050000 para las pruebas... y funciona.  Comprobado también en remoto y en el móvil!!!!

URL: https://obijuan.github.io/Web-iceprog/wiki/web-iceprog/webFPGA-tools/index.html

Estamos listo para pasar al siguiente paso: Comenzar la grabación de bytes!

### Escritura en la flash

Primero voy a mirar el datasheet de la flash, para comprender mejor la escritura de información... La grabación se hace siempre dentro de páginas de 256 bytes. En principio se pueden grabar bytes en cualquier dirección de la página...

Para tener las funciones de grabación de un byte, voy a seguir con el test-03.js... que lo renombro a test-04.js y seguimos por ahí.
OK... ya lo tengo funcionando, aunque todavía me queda pendiente la parte de la verificación

Volvemos al webFPGA tools para implementarlo en la GUI... LISTO!!! Ya tengo la grabación en la flash funcionando!

Estas son las pruebas. Accedemos a la dirección 0x040000 y borramos el bloque

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-11_03-webFPGA-tools-write-1.png)  

Ahora pinchamos en Grabar Byte, que por defecto graba el valor 0xAA. Al hacerlo efectivamente vemos este valor en la dirección 0x040000

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-11_04-webFPGA-tools-write-2.png)  

¡¡FUNCIONA!!! Y también en el móvil, claro...

## Jueves, 12-Febrero-2026

### WebFPGA-tools-02

#### Programación de Bitstream!

¡Ya funciona la carga de Bitstreams desde el móvil!!! ¡¡Vaaaaamos!!. Previamente hay que tener descargados en el dispositivo los bitstreams de prueba, que se quieren grabar. Por ejemplo estos: [test0.bin](https://github.com/Obijuan/Web-iceprog/raw/refs/heads/main/wiki/openfpgaloader-tests/test0.bin), [test7.bin](https://github.com/Obijuan/Web-iceprog/raw/refs/heads/main/wiki/openfpgaloader-tests/test7.bin)  

Al conectarse aparece en la parte inferior la zona para realizar la carga del bitstream. El primer paso es seleccionar el fichero .bin que previamente hemos descargado. Pinchamos en **Seleccionar archivo .bin**

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-12_01-webFPGA-bitstream-1.png)  

Seleccionamos el fichero a cargar. Por ejemplo test0.bin. Nos aparece en la interfaz

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-12_02-webFPGA-bitstream-2.png)  

Y ahora apretamos en el botón de **programar flash!!**. Tras unos segundos ya lo tenemos cargado!!!! Increible!!!!

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-12_03-webFPGA-bitstream-3.png)  

Cuando la barra llega al 100%, ¡¡Tenemos nuestro diseño cargado y lo vemos en la placa!!!

En este vídeo de youtube se muestra un ejemplo de funcionamiento:


[![Click to see the youtube video](http://img.youtube.com/vi/7_VkrUD0990/0.jpg)](https://www.youtube.com/watch?v=7_VkrUD0990)   

Esta es la situación de partida, con el bitstream `test0.bin` cargado. Se puede ver que el LED0 está encendido

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-12_04-webFPGA-bitstream-4.jpg)  

Ahora le damos a cargar el bitstream `test7.bin`. Cuando la barra de progreso llega al 100%, podemos ver cómo ahora es el led7 el que está encendido:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-12_05-webFPGA-bitstream-5.jpg)   

## Viernes, 13-Febrero-2026

### WebFPGA-tools-03

#### Programación de Bitstream!

En esta nueva versión metemos 2 botones de programación directa: blinky0 y blinky7. Es una pasada porque ahora se pueden grabar cosas muy rápidamente!!!! Este programa ya MOLA MUCHO!!!

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-13_01-webFPGA-blinkies-1.png)  

En este **vídeo de Youtube** se muestra en acción:

[![Click to see the youtube video](http://img.youtube.com/vi/eoOdnyZOr0s/0.jpg)](https://www.youtube.com/watch?v=eoOdnyZOr0s)   

#### Verificación

La última parte que queda es la verificación, para estar 100% seguros de que el bitstream se ha grabado correctamente. Lo voy a hacer en varias partes. Primero vamos a refactorizar el ejemplo inicial, para dividirlo en funciones: test-05.js

## Lunes, 16-Febrero-2026

### FPGA RetroHub

Hoy he hecho la aplicación FPGA-Retrohub, que permite seleccionar el sistema retro sólo con un botón

Esta es la interfaz en una tablet:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-16_01-fpga-retrohub-1.png)  

Este es el escenario montado. Es necesario colocar la Multimedia shield a la Alhambra-II. Se conecta a un monitor VGA y a un teclado PS2:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-16_02-fpga-retrohub-2.jpg)  

En este vídeo de Youtube se muestra en acción

[![Click to see the youtube video](http://img.youtube.com/vi/AOVAWSmQFgc/0.jpg)](https://www.youtube.com/watch?v=AOVAWSmQFgc)   

También funciona en el móvil:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-16_03-fpga-retrohub-3.jpg)  

## Lunes, 17-Febrero-2026

### WebFPGA-tools-04

#### Verificación

Retomo la verificación, que no consigo que funcione. Hay problemas al leer... parece que no se está leyendo la información correctamente. Lo que voy a hacer es un bucle para leer los 256 primeros bytes. Siempre se debería leer lo mismo...

He descubierto algo del comportamiento del FTDI. Si se le piden 256 bytes y devuelve menos, en la próxima lectura va a incluir los bytes que faltan, y luego los nuevos pedidos... Esto tiene sentido. De momento lo he tuneado borrando los buffers antes de cada lectura. Voy a ir de momento por este camino, que no es el óptimo, pero quiero poder leer toda la memoria y verificarla. Luego lo optimizamos...

OK.. parece que este enfoque funciona. Se lee el bitstream completo de la flash, y una vez leido se contrasta con el contenido del bitstream del fichero. He hecho un par de pruebas y de momento está funcionando muy bien. No tarda demasiado tiempo en hacer la verificación

LISTO!! El programa test-05.js lo damos por finalizado! Ya verifica de puta madre!!!

Así es como queda el log final:

```bash
USB abierto
✅ MPSSE: INIT: OK!
✅FLASH-ID:  0xef 0x40 0x16 0x0
Cdone: low
File: C:\fakepath\test7.bin
Length: 135100
erase 64kB sector at 0x0..
erase 64kB sector at 0x10000..
erase 64kB sector at 0x20000..
✅Erase
Length: 135100
Total 256 bytes blocks: 527
0
50
100
150
200
250
300
350
400
450
500
✅Program
* Leyendo bitstream de la flash...135100 bytes
  -Leidos: 0
  -Leidos: 12800
  -Leidos: 25597
  -Leidos: 38382
  -Leidos: 51182
  -Leidos: 63978
  -Leidos: 76705
  -Leidos: 89423
  -Leidos: 102223
  -Leidos: 115016
  -Leidos: 127785
  -Leidos: 135100
* Verificando...
✅Verify: OK!
FLASH: Power down...
Configurando FPGA...
cdone: high
✅FPGA Lista!
Bye.
```
Como ya está listo el test-05.js, Pasamos ahora al **WebFPGA-tools-04**. Incluimos un checkbox de verificación, que por defecto está activo. Al cargar un programa automáticamente se realiza la verificación, y se muestra en la barra de progreso

Estas es la interfaz:

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-17_01-webFPGA-verify-1.png)   

Confirmado que funciona en el chrome remoto y también en el móvil!!!

Con esto queda finalizada esta parte de acceso al webusb para programar la flash de la FPGA

Para el futuro: Estaría bien meter dentro de la propia biblioteca ftdi.js el acceso también al puerto serie, y poder realizar comunicaciones serie con los circuitos de la FPGA. Esta parte es complicada, y no tengo claro si funcionará con el móvil, pero es una línea interesante para seguir

### WebFPGA-tools-05

En esta apliación, que es la continuación de la anterior, vamos a comunicarnos con la FPGA por el puerto serie. La idea es aprender, a base de prueba y error. No tengo claro si lo conseguiré, pero bueno... hay que intentarlo!

El spi se utiliza por el interfaz 0 (A). En la primera prueba he "reclamado" la interfaz 1 (B), y ha funcionado. No se ha producido ningún error y en la estructura interna de device veo la propiedad claim=true... así que parece que todo bien de momento

wow! He hecho una primera prueba rápida de enviar un carácter desde el PC al ftdi... y ¡se enciende el LED TX de transmisiones! Es decir, la FPGA está recibiendo algo por el pin serie (rx)!!! Todavía no sé si se ha configurado bien la transmisión, y si se va a recibir algo... pero está vivo!!!!

Funciona!! En ambas direcciones... a 115200 baudios!! Es la caña!!!!

Y en el movil también ha funcionado!!!! Increible!!!!!! :-)

En este pantallazo se ve en el navegador. El texto de "Hola! Soy tu Alhambra-II :-)" lo ha enviado el circuito de la Alhambra. El text 123 se ha enviado hacia la Alhambra, y esta ha hecho eco, mostrándose en la pantalla...

![](https://github.com/Obijuan/Web-iceprog/blob/main/wiki/web-iceprog/2026-02-17_02-webFPGA-uart-1.png)  

Funciona muy bien... Solo hay un problema detectado, y es que si se escribe en la caja un texto de más de un carácter, se recibe el primero y luego cosas extrañas. Es posible que sea por el sistema de eco de la alhambra... el receptor es muy antiguo... En los leds sí que se ve el último número introducido, por lo que la transmisión es correcta... Estoy casi seguro de que lo que falla es el eco (vamos, el circuito de la alhambra)



🚧 TODO  🚧


