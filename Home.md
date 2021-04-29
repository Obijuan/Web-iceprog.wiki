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




