# CuentaFajos — firmware

Releases públicos del firmware del CuentaFajos (ESP32). Acá solo se publican los
`firmware.bin` compilados; el código fuente está en un repositorio privado.

La app Android lee el último release de este repo para actualizar los equipos por
Bluetooth, sin credenciales.

Cada release tiene que:

- usar el tag `vX.Y.Z`, igual a `FIRMWARE_VERSION` del firmware compilado;
- incluir el asset `firmware.bin`.
