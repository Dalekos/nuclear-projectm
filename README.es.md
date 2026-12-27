# Visualizador projectM para Nuclear

[English](README.md) · **Español**

¡Hola! Bienvenido a este proyecto. No soy programador, así que ten en cuenta que he creado este proyecto utilizando Codex, de OpenAI. Me gustó mucho el proyecto xfce-winxp-tc y, al usarlo, quise recuperar el Windows Media Player que teníamos en el Windows XP original. Por eso, empleando Nuclear como reproductor multimedia y projectM, le pedí ayuda a Codex para hacerlo realidad. ***Puede contener errores***, pero estaré encantado de conocer tus opiniones. ¡Besos y que lo disfrutes!

***Aquí comienza lo que escribió Codex***

Añade **Visualizador** debajo de **Dashboard**. La cola de reproducción y los controles inferiores permanecen accesibles. Con clic derecho puedes cambiar de preset, fijar un favorito, elegir calidad o mostrar solo la carátula. Haz doble clic para alternar la pantalla completa y usa **Esc** para salir.

[Descargar el visualizador completo para Debian 13 x86-64](descargas/visualizador-linux-amd64.tar.gz) · [Descargar solo el plugin](descargas/plugin.zip)

![Visualizador projectM en Nuclear. La cola y los controles siguen visibles.](capturas/visualizador-nuclear.png)

[Ver otro preset](capturas/visualizador-nuclear-otro-preset.png)

## Instalar en Debian 13

La referencia de compatibilidad es Nuclear 1.59 en Linux. La descarga completa contiene `plugin/`, `motor/` y el binario del motor para x86-64. Las bibliotecas y los presets se instalan con APT.

```sh
sudo apt install python3 pulseaudio-utils libprojectm3 projectm-data fonts-dejavu-core libegl1 libgl1 libpulse0 libjpeg62-turbo
```

La sesión necesita PulseAudio o PipeWire con compatibilidad PulseAudio (`pipewire-pulse`) y systemd de usuario. Conserva la carpeta extraída en un lugar estable, por ejemplo, dentro de tu carpeta personal.

1. Dentro de la carpeta del visualizador, ejecuta `./motor/setup` para activar el motor local.
2. En Nuclear, abre **Preferences → Plugins → Installed → Add Plugin** y selecciona la carpeta **plugin**. Si descargaste solo `plugin.zip`, descomprímelo primero y selecciona la carpeta que contiene `package.json`.
3. Ejecuta `./motor/setup --address` y pega el resultado en **projectM · Dirección del motor local**, en las preferencias de plugins de Nuclear. Hazlo una vez por instalación. La dirección es privada.
4. Abre **Visualizador** y reproduce una pista en Nuclear.

El motor escucha en `127.0.0.1` y lee la salida de audio de Nuclear mediante su monitor de reproducción. Envía imágenes al plugin en esa misma máquina. El visualizador funciona sin WinTC.

Si falta el binario o tu arquitectura es otra, compílalo antes del paso 1.

```sh
sudo apt install g++ make pkg-config libprojectm-dev libpulse-dev libjpeg62-turbo-dev libegl-dev libgl-dev
make -C motor
```

Para quitarlo, elimina el plugin desde Nuclear y ejecuta `./motor/setup --stop`.

Si ya tienes instalada la versión de desarrollo con el mismo identificador, quítala desde Nuclear antes de añadir la versión de esta carpeta.

## Licencia

El código del proyecto se publica bajo la [licencia MIT](LICENSE), con aviso de DalekosG. Las dependencias conservan sus propios avisos. [Avisos del visualizador](licencias-terceros/README.md)

Las carátulas, iconos y otros elementos de terceros visibles en las capturas conservan sus derechos de origen.
