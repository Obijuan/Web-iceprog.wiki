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


## Jueves, 30-Abril-2021 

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




