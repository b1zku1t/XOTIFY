# Empaquetado de XOTIFY

El flujo privado [XOTIFY para Windows](.github/workflows/xotify-build.yml) genera la edición portátil x64 con `xotify.exe`, su marcador portátil y la licencia. Extrae todos los archivos juntos.

En otros sistemas puedes compilar con `cargo build --locked --release`. Los scripts de `packaging/` conservan los formatos nativos para compilar paquetes en tu propio entorno.
