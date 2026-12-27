# projectM Visualizer for Nuclear

**English** · [Español](README.es.md)

Hi! welcome to this project, i'm not a programmer so you must understand that this project i made it with Codex from OpenAI. I really liked the xfce-winxp-tc project and since i have it i wanted back the windows media player that we has in original windows xp. So using Nuclear as media player and using projectM i asked codex for help to make it real. ***IT CAN BE BUGGY*** but i'll be glad to read your opinions. Kisses and enjoy!

***Here start what codex wrote***

Adds a **Visualizador** view below **Dashboard** in Nuclear. The queue and playback controls remain visible. Right-click to switch or pin presets, change rendering quality, or display the album cover. Double-click to toggle fullscreen and press **Esc** to exit.

[Download the full visualizer for Debian 13 x86-64](descargas/visualizador-linux-amd64.tar.gz) · [Download the plugin only](descargas/plugin.zip)

![projectM in Nuclear with the queue and playback controls visible](capturas/visualizador-nuclear.png)

[See another preset](capturas/visualizador-nuclear-otro-preset.png)

## Install on Debian 13

The reference version is Nuclear 1.59 on Linux. The full download contains `plugin/`, `motor/`, and an x86-64 engine binary. APT provides the libraries and presets.

```sh
sudo apt install python3 pulseaudio-utils libprojectm3 projectm-data fonts-dejavu-core libegl1 libgl1 libpulse0 libjpeg62-turbo
```

You'll need PulseAudio or PipeWire with PulseAudio compatibility (`pipewire-pulse`), plus a systemd user session. Keep the extracted folder in a permanent location, such as your home directory.

1. In the extracted visualizer folder, run `./motor/setup` to start the local engine.
2. In Nuclear, go to **Preferences → Plugins → Installed → Add Plugin** and select the **plugin** folder. If you downloaded `plugin.zip` separately, extract it and select the folder containing `package.json`.
3. Run `./motor/setup --address` and paste the result into **projectM · Dirección del motor local** in Nuclear's plugin preferences. You only need to do this once per installation. Keep the address private.
4. Open **Visualizador** and play a track in Nuclear.

The engine listens on `127.0.0.1`, reads Nuclear's playback monitor, and sends frames to the plugin on the same machine. The visualizer works without WinTC.

If you need to build the engine for your architecture, run these commands before step 1.

```sh
sudo apt install g++ make pkg-config libprojectm-dev libpulse-dev libjpeg62-turbo-dev libegl-dev libgl-dev
make -C motor
```

To uninstall it, remove the plugin from Nuclear and run `./motor/setup --stop`.

If you installed an earlier development build with the same plugin ID, remove it in Nuclear before adding this version.

## License

The project's code is released under the [MIT license](LICENSE), with a copyright notice for DalekosG. Dependencies retain their own notices. [Visualizer notices](licencias-terceros/README.md)

Third-party cover art, icons, and other elements shown in screenshots remain subject to their respective rights.
