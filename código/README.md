# Código

[← Volver al README](../README.md)

Aquí irá el código del mini teclado. **Todavía no hay código ni se ha decidido nada de software:** el proyecto está en la etapa de hardware.

## Ideas por evaluar

Son propuestas iniciales sin verificar, no decisiones:

- **Entorno:** Arduino o PlatformIO; CircuitPython/KMK como otra opción. QMK/Vial no serían compatibles con ESP32.
- **Capas:** una de números y otra de atajos, como hace Micropad.
- **Perilla:** girar para el volumen, presionar para silenciar. En Micropad, una presión larga cambia de capa.
- **Abrir programas:** enviar F13 a F24 y asignarlas en Windows con AutoHotkey.
- **Domótica:** por ejemplo, Home Assistant. El Wi-Fi del ESP32-S3 es solo de 2.4 GHz.

## Reglas

- No guardar contraseñas en las macros.
- No subir credenciales de Wi-Fi ni tokens de domótica.
- Si se usa código de terceros, registrarlo antes en [créditos](../docs/creditos.md).
