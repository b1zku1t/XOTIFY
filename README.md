<p align="center"><img src="packaging/icons/xotify.svg" width="112" alt="Símbolo de XOTIFY"></p>

# XOTIFY

Cliente personal de Spotify para Windows, macOS y Linux. El símbolo marfil, la paleta carbón y la tipografía vienen de la identidad visual de [XØSEC](https://github.com/b1zku1t/xosec-landing).

- Biblioteca, búsqueda, listas, cola, letras y archivos locales.
- Spotify Connect y reproducción local con el motor integrado o Spotify Soloist, según la plataforma.
- Mini reproductor, ecualizador, visualizadores y temas personalizados.

## Windows portátil

Descarga el ZIP **XOTIFY-Windows-x64** desde [Releases](https://github.com/b1zku1t/XOTIFY/releases/latest) o [Actions](https://github.com/b1zku1t/XOTIFY/actions/workflows/xotify-build.yml). Extrae el ZIP completo y abre `xotify.exe`. Deja `xotify-portable.txt` al lado del ejecutable para que tus datos se guarden en `xotify-data`.

Para cambiar de versión, cierra XOTIFY y reemplaza los archivos del programa conservando `xotify-data`.

## Primer inicio

1. En el [panel de desarrolladores de Spotify](https://developer.spotify.com/dashboard), crea un registro para XOTIFY en tu cuenta Spotify Premium.
2. Agrega `http://127.0.0.1:8989/login` como URI de redirección y selecciona **Web API**.
3. Copia el **Client ID** en XOTIFY y acepta el acceso desde tu navegador.
4. Para reproducir en el equipo, elige el motor integrado o Spotify Soloist en el selector de dispositivos. La reproducción requiere Premium.

### Spotify Soloist

Cuando aparezca **Configurar Soloist**, sigue los pasos de la aplicación para registrar tu clave y emparejar el reproductor. El motor integrado también se puede seleccionar desde ese panel.

### Temas

En **Configuración → Apariencia** puedes elegir claro, oscuro, el tema del sistema o un tema personalizado. El selector de temas ofrece acceso a la carpeta de temas y permite asignar colores distintos a los modos claro y oscuro.

### Ayuda

Si Spotify limita las solicitudes, espera a que se restablezca el acceso. Si una canción falla, verifica la sesión Premium, que el equipo sea el dispositivo activo y que la pista esté disponible en tu cuenta.

## Compilar

La versión de Rust está fijada en `rust-toolchain.toml`. En Windows se necesitan MSVC, CMake, LLVM y GLEW de vcpkg para MilkDrop. En Linux se necesitan además las bibliotecas de desarrollo de ALSA, PipeWire, XKB y Wayland.

```sh
cargo build --locked --release
```

El ejecutable queda en `target/release/` con el nombre `xotify` o `xotify.exe`.

## Actualizaciones

Las versiones de XOTIFY están en [Releases](https://github.com/b1zku1t/XOTIFY/releases). Puedes usar la misma versión portátil en varios equipos y conservar una carpeta de datos distinta en cada uno.

## Licencia

[Licencia MIT](LICENSE).
