# Conexiones

[← Volver al README](../README.md)

> **Por confirmar.** Son las conexiones de [Micropad](https://github.com/George3235/Makro_Pad), el diseño base propuesto, para la Waveshare ESP32-S3-Zero. Los pines coinciden en su README y en su código, pero no se han probado. Si cambia la placa o el diseño, hay que revisarlas.

## Pines

| Función | GPIO |
|---|---|
| Columna 0 | 1 |
| Columna 1 | 2 |
| Columna 2 | 12 |
| Fila 0 | 3 |
| Fila 1 | 4 |
| Fila 2 | 5 |
| Encoder DT | 6 |
| Encoder CLK | 7 |
| Encoder SW (botón) | 8 |

## Matriz y diodos

Las 9 teclas forman una matriz de 3 × 3, con un diodo 1N4148 por tecla para evitar pulsaciones falsas:

```text
Fila ──(ánodo) ▶| (cátodo, la franja)── Switch ── Columna
```

Las filas usan pull-up interno y las columnas se activan en bajo, una a la vez.

## Pendiente antes de soldar

- Confirmar en la documentación de la placa la alimentación del encoder. Los pines del ESP32-S3 trabajan a 3.3 V, y el README de Micropad no indica cómo conectar la alimentación y tierra del KY-040.
- Revisar en la hoja de datos del ESP32-S3 si el GPIO 3 tiene restricciones al arrancar.
- Hacer un diagrama de conexiones propio.
