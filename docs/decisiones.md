# Decisiones

[← Volver al README](../README.md)

## Decidido

| Decisión | Razón |
|---|---|
| Microcontrolador **ESP32-S3** | Tiene USB nativo (puede funcionar como teclado), Wi-Fi y Bluetooth LE, así que permite agregar domótica sin cambiar de placa |
| Conexión y alimentación **por USB**, sin batería | El Wi-Fi gastaría rápido una batería, que además agrega costo, circuito de carga y cuidados |
| **9 teclas y una perilla** (encoder rotatorio con botón) | La perilla cuesta poco y el diseño base propuesto ya trae su espacio |
| **Teclas (keycaps) DSA impresas en 3D** | Ahorra unos $285 MXN y permite poner un ícono por atajo |
| **Switches comprados** | Llevan resorte y contactos metálicos; no se pueden imprimir |
| **Impresión 3D hecha por otra persona** | Se cotiza por separado |

## Por confirmar

| Propuesta | Razón |
|---|---|
| Placa **Waveshare ESP32-S3-Zero** (4 MB de flash, 2 MB de PSRAM, USB-C, 23.5 × 18 mm) | Hay una carcasa gratuita diseñada para ella |
| Diseño base **Micropad** | Tiene 3 × 3 teclas y una perilla, con archivos 3D y código disponibles |
| **Paquete de 24 switches Gateron** en Amazon | Opción encontrada hasta ahora |
| **UNIT Electronics** para placa, perilla y diodos | Tiene las tres piezas |

El software no se ha decidido. Las ideas recibidas están en [código](../código/README.md).

## Alternativas descartadas

| Opción | Razón |
|---|---|
| Raspberry Pi Pico W | QMK no aprovecha su Bluetooth y usa micro-USB |
| Waveshare RP2040-Zero | Era la mejor opción solo por cable (compatible con QMK/Vial), pero no tiene Wi-Fi |
| nRF52840 (tipo nice!nano) | Ideal para Bluetooth con batería, pero no tiene Wi-Fi |
