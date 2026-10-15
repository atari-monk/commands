# GPU Screen Recorder — Ubuntu Wayland Setup

## 1. Configuration

- OS: Ubuntu 26.04
- Desktop: GNOME
- Display server: Wayland
- GPU: Intel
- Resolution: 1920×1080
- FPS: 30
- Video codec: H.264
- Video container: MP4
- Audio-only container: MKV
- Recording directory: `~/Videos`

## 2. Install dependencies

```bash
sudo apt update
sudo apt install flatpak xdg-desktop-portal xdg-desktop-portal-gnome pipewire wireplumber pipewire-pulse ffmpeg
```

Add Flathub:

```bash
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Install GPU Screen Recorder:

```bash
sudo flatpak install --system flathub com.dec05eba.gpu_screen_recorder
```

## 3. Verify installation

```bash
flatpak run --command=gpu-screen-recorder com.dec05eba.gpu_screen_recorder --version
```

List audio devices:

```bash
flatpak run --command=gpu-screen-recorder com.dec05eba.gpu_screen_recorder --list-audio-devices
```

Identify your microphone device. Example:

```text
device:alsa_input.usb-Solid_State_System_Co._Ltd._JEEMAK_010000000000-00.mono-fallback
```

## 4. Create recording directory

```bash
mkdir -p "$HOME/Videos"
mkdir -p "$HOME/.local/bin"
```

## 5. Create the recording controller

Create the script:

```bash
code "$HOME/.local/bin/gsr-start"
```

Paste:

```bash
#!/usr/bin/env bash

APP="com.dec05eba.gpu_screen_recorder"

MIC="device:alsa_input.usb-Solid_State_System_Co._Ltd._JEEMAK_010000000000-00.mono-fallback"

OUTPUT="$HOME/Videos"
TIMESTAMP=$(date +%F_%H-%M-%S)

mkdir -p "$OUTPUT"

case "$1" in

    desktop-audio)
        NAME="desktop-audio"
        AUDIO_SOURCE="default_output"
        ;;

    narration)
        NAME="narration"
        AUDIO_SOURCE="$MIC"
        ;;

    video)
        NAME="video"
        AUDIO_ARGS=()
        ;;

    desktop)
        NAME="desktop"
        AUDIO_ARGS=(-a default_output)
        ;;

    normal)
        NAME="normal"
        AUDIO_ARGS=(-a "default_output|$MIC")
        ;;

    separate)
        NAME="separate"
        AUDIO_ARGS=(-a default_output -a "$MIC")
        ;;

    *)
        echo "Usage: gsr-start {desktop-audio|narration|video|desktop|normal|separate}"
        exit 1
        ;;
esac

# Audio-only recording modes

if [[ "$1" == "desktop-audio" || "$1" == "narration" ]]; then

    flatpak run --command=gpu-screen-recorder "$APP" \
        -ac opus \
        -ab 192 \
        -a "$AUDIO_SOURCE" \
        -o "$OUTPUT/${NAME}-${TIMESTAMP}.mkv" \
        >/tmp/gsr.log 2>&1 &

else

    # Video recording modes

    flatpak run --command=gpu-screen-recorder "$APP" \
        -w portal \
        -f 30 \
        -k h264 \
        "${AUDIO_ARGS[@]}" \
        -o "$OUTPUT/${NAME}-${TIMESTAMP}.mp4" \
        >/tmp/gsr.log 2>&1 &

fi
```

Make executable:

```bash
chmod +x "$HOME/.local/bin/gsr-start"
```

Make sure `~/.local/bin` is in your PATH.

## 6. Available recording modes

Start recording using one of these commands:

| Command                   | Video | Desktop audio | Microphone |
| ------------------------- | ----- | ------------- | ---------- |
| `gsr-start desktop-audio` | No    | Yes           | No         |
| `gsr-start narration`     | No    | No            | Yes        |
| `gsr-start video`         | Yes   | No            | No         |
| `gsr-start desktop`       | Yes   | Yes           | No         |
| `gsr-start normal`        | Yes   | Yes           | Yes, mixed |
| `gsr-start separate`      | Yes   | Separate      | Separate   |

**Desktop Audio Only mode:**

Records only the system audio output, without capturing the screen or microphone.

**Narration mode:**

Records only microphone audio, without capturing the screen or desktop audio.

**Separate mode:**

Desktop audio and microphone are recorded as independent audio tracks in the same video container.

## 7. Create pause and stop commands

Pause:

```bash
code "$HOME/.local/bin/gsr-pause"
```

Paste:

```bash
#!/usr/bin/env bash
pkill -SIGUSR2 -f '^gpu-screen-recorder'
```

Stop:

```bash
code "$HOME/.local/bin/gsr-stop"
```

Paste:

```bash
#!/usr/bin/env bash
pkill -SIGINT -f '^gpu-screen-recorder'
```

Make executable:

```bash
chmod +x "$HOME/.local/bin/gsr-pause"
chmod +x "$HOME/.local/bin/gsr-stop"
```

## 8. Configure GNOME keyboard shortcuts

Open:

**Settings → Keyboard → View and Customize Shortcuts → Custom Shortcuts**

Create these shortcuts:

| Shortcut   | Command                   |
| ---------- | ------------------------- |
| Ctrl + F5  | `gsr-start desktop-audio` |
| Ctrl + F6  | `gsr-start narration`     |
| Ctrl + F7  | `gsr-start video`         |
| Ctrl + F8  | `gsr-start desktop`       |
| Ctrl + F9  | `gsr-start separate`      |
| Ctrl + F10 | `gsr-start normal`        |
| Ctrl + F11 | `gsr-pause`               |
| Ctrl + F12 | `gsr-stop`                |

## 9. Test the configuration

1. Press Ctrl + F5.
2. Check that desktop audio recording starts.
3. Play some audio on your computer.
4. Press Ctrl + F12 to stop.
5. Check the resulting audio file in `~/Videos`.

Test each recording mode separately.

For video recording:

1. Press Ctrl + F8.
2. Select your monitor in the GNOME screen-sharing dialog.
3. Confirm recording.
4. Press Ctrl + F11 to pause.
5. Press Ctrl + F11 to resume.
6. Press Ctrl + F12 to stop.
7. Check the resulting video in `~/Videos`.

Inspect errors:

```bash
cat /tmp/gsr.log
```

Check PipeWire:

```bash
systemctl --user status pipewire wireplumber
```

Check screen-sharing portals:

```bash
systemctl --user status xdg-desktop-portal xdg-desktop-portal-gnome
```

**Important:** Do not start another recording while one is already running.

## 10. Uninstall

```bash
sudo flatpak uninstall com.dec05eba.gpu_screen_recorder
```

Optionally remove Flathub:

```bash
sudo flatpak remote-delete flathub
```

Do not remove Flathub if other applications depend on it.

**Upstream documentation:**

https://github.com/dec05eba/gpu-screen-recorder

## Implementation notes

1. The microphone device name must match your actual system. Check it with `--list-audio-devices`.
2. The commands for separate audio tracks should be tested against your installed GPU Screen Recorder version, particularly track ordering and container compatibility.
3. Audio-only recordings use MKV with Opus audio encoding.
4. Desktop Audio Only uses `default_output` as its audio source.
5. Narration uses the configured microphone device.
6. GNOME shortcuts execute the scripts, but the Wayland screen-sharing permission dialog may still appear when starting a screen recording.

The result is a single, reusable recording setup with six recording modes and keyboard shortcuts.
