# Lista de materiales

[← Volver al README](../README.md)

> La electrónica principal ya se compró; ver [Compras reales](#compras-reales). La estimación se conserva como referencia, con precios en MXN consultados el 27 de diciembre de 2026. Los de Amazon y Mercado Libre no se vieron en la publicación.

## Estimación inicial

| Pieza | Cantidad | Dónde | Precio | Confianza |
|---|---|---|---|---|
| Waveshare ESP32-S3-Zero | 1 | [UNIT](https://uelectronics.com/producto/esp32-s3-zero-tarjeta-de-desarrollo/) | $229 | Visto en la tienda |
| Encoder KY-040 | 1 | [UNIT](https://uelectronics.com/producto/encoder-rotativo-ky-040/) | $23 | Visto en la tienda |
| Diodo 1N4148 | 9 (comprar 10) | [UNIT](https://uelectronics.com/?s=1N4148&post_type=product) | $10 | Visto en la tienda |
| Switches tipo MX (modelo por confirmar) | 9 (paquete de 24) | [Amazon](https://www.amazon.com.mx/YMDK-Gateron-SMD-Interruptores-Transparente/dp/B07K82MH4L) | ~$164 | Resultado de búsqueda, sin verificar |
| Cable USB-A a USB-C **de datos**, cable delgado (26-28 AWG) y 4 tornillos de 8 mm | 1 juego | Tienda local | ~$100 a $200 | Estimación |
| Envío de UNIT | 1 | [Tarifas](https://uelectronics.com/metodos-de-envio/) | $89 a $150 | Las páginas de la tienda se contradicen |
| Carcasa, perilla y 9 teclas impresas | 1 juego | Por definir | Pendiente | Por cotizar |

**Total estimado: $600 a $800 MXN**, sin impresión 3D ni herramientas. También se necesitan cautín y estaño.

## Compras reales

Precios pagados, en MXN. Corresponden a la fecha de cada compra y pueden haber cambiado desde entonces.

### Comprado

Primera compra: 28 de diciembre de 2026, en UNIT Electronics.

| Pieza | Modelo | Cantidad | Subtotal |
|---|---|---|---|
| Placa | Waveshare ESP32-S3-Zero, sin pines soldados | 1 | $229.00 |
| Encoder | KY-040 | 1 | $23.00 |
| Diodos | 1N4148, 300 mA, 100 V | 10 | $10.00 |
| Tira de pines | Header macho de 40 pines, 2.54 mm, negro | 1 | $3.00 |
| Cables Dupont macho-macho | 20 cm | 1 juego | $23.00 |
| Cables Dupont macho-hembra | 20 cm | 1 juego | $21.00 |
| Cable USB tipo C | 6 A | 1 | $35.00 |
| Envío | | | $122.74 |
| **Total** | | | **$466.74** |

### Por comprar

| Pieza | Estado |
|---|---|
| Switches tipo MX | Modelo por confirmar |
| 4 tornillos de 8 mm | Pendiente |
| Carcasa, perilla y 9 teclas impresas | Por cotizar |

## Otras opciones de compra

- **Placa:** en Mercado Libre, ~$160 a $300 (sin verificar). Suelen ser genéricas: comparar medidas y pines con la Waveshare.
- **Switches:** en Mercado Libre, 10 Gateron café por ~$170 (sin verificar). Ignite Store tiene tienda física en Mérida, pero sus switches estaban agotados.
- **Switches por unidad:** no se encontró una tienda que los confirme. Preguntar por "switches mecánicos tipo MX sueltos"; conviene si los 9 cuestan menos de ~$160.
- **Evitar** switches "low profile" u "ópticos".
- **Recoger en UNIT es gratis**, después de recibir el correo de confirmación. Sucursales: Centro (CDMX) y Huerto 87 (Guadalajara). Zacatenco y Copilco reabren el 11 de enero de 2027.

## Compra en dos partes

1. Placa, perilla y diodos, para hacer pruebas antes de gastar en lo demás. **Hecha** el 28 de diciembre de 2026.
2. Switches e impresión 3D. **Pendiente.**

## Consumo eléctrico

Se conectará por USB-A a un hub que ya alimenta otros periféricos. El total estimado, con el macropad, es de 400 a 800 mA (sin medir).

- Un puerto USB 3.0 da hasta 900 mA y debería alcanzar; uno USB 2.0 da hasta 500 mA y quedaría justo o se pasaría.
- **Pendiente:** confirmar la versión del hub y si tiene cargador propio.
- Síntomas de falta de energía: desconexiones o reinicios. Soluciones: bajar la iluminación de los otros periféricos, conectar directo a la laptop o usar un hub con cargador.
