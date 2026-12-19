# Raspberry Pi 3 Setup — Phases 2–5

This is a from-scratch setup guide for the Raspberry Pi 3 Model B ([ADR 0005](adr/0005-target-board-pi-3b.md)) running the Digi Pro HAT, taking it from a blank SD card through [Phase 2 and Phase 3](delivery-plan.md#phases-23--wire-in-the-real-engines-can-happen-in-parallel-and-dont-need-the-pi-yet) of the delivery plan (getting the real go-librespot and mpv Engines installed and smoke-tested on the actual board), Phase 4 (both Engines sharing the HAT), and [Phase 5](#phase-5--buttons-and-leds) (building the controller on the Pi and bringing up the buttons and LEDs). It assumes default Raspberry Pi OS (64-bit), no monitor/keyboard — everything over SSH.

Steps marked **✅ Already done** are recorded here for completeness (so this doc works as a full rebuild guide too) — skip them on the current board and jump to [Phase 2: go-librespot](#phase-2--go-librespot). Steps marked **☐ To do** are the actual work ahead of you right now.

Read [CONTEXT.md](../CONTEXT.md) first if any term here (Source, Engine, Eject, Station) is unfamiliar — this doc uses that vocabulary throughout.

## 1. Flash the OS — ✅ already done, recorded for rebuilds

1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on your PC.
2. Pick **Raspberry Pi OS Lite (64-bit)** — no desktop needed, this is a headless appliance. Pick **Raspberry Pi 3** as the device.
3. Before writing, click the gear icon (or press Ctrl+Shift+X) for the advanced options and set, in one pass:
   - Hostname (e.g. `winampdeck`)
   - Enable SSH, "Use password authentication" (or paste a public key if you prefer key-based auth)
   - Username/password
   - Wi-Fi SSID/password + your country code, *if* you're not using Ethernet
   - Locale/timezone/keyboard layout
4. Write the image, insert the SD card into the Pi, connect the Digi Pro HAT to the 40-pin header (see [wiring.md](wiring.md) if this is a fresh board), and power on with the 5V/2.5A micro-USB supply ([ADR 0005](adr/0005-target-board-pi-3b.md) — the Pi 3 powers over micro-USB, unlike the Pi 4's USB-C).
5. From your PC:
   ```bash
   ssh <username>@<hostname>.local
   # or, if mDNS resolution doesn't work on your network, find the IP from your router and:
   ssh <username>@<ip-address>
   ```

## 2. Base system update — ✅ already done, recorded for rebuilds

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

Reconnect via SSH after the reboot. Useful tools for everything below:

```bash
sudo apt install -y git curl socat alsa-utils i2c-tools
```

(`socat` talks to mpv's JSON IPC socket in Phase 3; `alsa-utils` gives you `aplay`/`speaker-test`; `i2c-tools` gives you `i2cdetect`.)

## 3. Enable the Digi Pro HAT's audio — ✅ already done

The Digi Pro HAT (a HiFiBerry Digi+ Pro clone) needs its own overlay, not the Pi's onboard audio. In `/boot/firmware/config.txt`:

```ini
dtparam=audio=off
dtoverlay=hifiberry-digi-pro
```

Reboot, then verify:

```bash
aplay -l
# should list: card 0: sndrpihifiberry ...

speaker-test -D hw:0,0 -c 2 -t sine
# should produce audible sound on both channels; Ctrl+C to stop
```

Confirmed working on the real board 2026-09-22 — see [ADR 0004](adr/0004-audio-device-sharing.md).

## 4. Enable I2C — ✅ already done

Needed for the MCP23017 (buttons/LEDs) and the LCD's I2C backpack (Phases 5/7 — not needed yet for Phases 2–3, but already on from the hardware bring-up). In `/boot/firmware/config.txt`:

```ini
dtparam=i2c_arm=on
```

And make sure the kernel module is loaded (wasn't automatic on this image):

```bash
echo i2c-dev | sudo tee -a /etc/modules
sudo reboot
```

Verify:

```bash
i2cdetect -y 1
# should show 0x3B as UU (WM8804, already owned by its kernel driver — expected)
```

See [wiring.md](wiring.md#the-shared-i2c1-bus) for the full bus layout.

## 5. Set up the shared `dmix` audio device — ✅ already done

Both Engines (go-librespot and mpv) need to share the one physical output without an `EBUSY` collision when both are running ([ADR 0004](adr/0004-audio-device-sharing.md)). `/etc/asound.conf`:

```
pcm.hifiberry {
    type hw
    card sndrpihifiberry
}

pcm.dmixer {
    type dmix
    ipc_key 1024
    ipc_key_add_uid false
    slave {
        pcm "hifiberry"
        channels 2
        rate 48000
    }
}

ctl.dmixer {
    type hw
    card sndrpihifiberry
}
```

`pcm.!default` is deliberately left alone — both Engines below are pointed at `dmixer` explicitly by name, not at the system default. Already confirmed on this board: two concurrent `speaker-test -D dmixer` processes (440Hz/880Hz) played simultaneously with no `EBUSY`.

> **Since Phase 12** the Deck's `asound.conf` is [audio/asound.conf](../audio/asound.conf) in the repo: the above plus the `deck` device, which also feeds the loopback card the spectrum analyzer records from. `install.sh` puts it in `/etc` on a Pi that has none, and loads the loopback module ([Phase 12](#phase-12--real-spectrum-analyzer)). Both Engines play to `plug:deck`.

---

## Phase 2 — go-librespot

**Goal** (per the [delivery plan](delivery-plan.md)): get go-librespot running for real, control it like the panel eventually will, confirm metadata/event flow, and confirm the auto-switch device-ID filtering actually works from a real phone.

### 5.1 Install go-librespot — ✅ done 2026-09-23

Pick **one** of the two options below, not both — the prebuilt binary is simpler and sufficient for this smoke test.

**Option A (preferred): prebuilt binary.** Check the [go-librespot releases page](https://github.com/devgianlu/go-librespot/releases) for a prebuilt `linux-arm64` (or `arm64`) binary — this is a single static Go binary, no runtime dependencies:

```bash
mkdir -p ~/go-librespot && cd ~/go-librespot
curl -LO https://github.com/devgianlu/go-librespot/releases/latest/download/go-librespot_linux_arm64.tar.gz
tar xzf go-librespot_linux_arm64.tar.gz
chmod +x go-librespot
```

(Confirm the exact release asset filename on the actual releases page — naming may have changed since this was written. Verify what you got with `file go-librespot` — it should report an ELF aarch64 executable, not a directory.)

If this worked, skip Option B entirely and go straight to [5.2 Configure it](#52-configure-it--to-do).

Once the Deck runs under systemd, replacing the binary with a newer release is a separate procedure: see [Updating go-librespot](#updating-go-librespot).

**Option B (fallback): build from source** — only if no prebuilt arm64 binary is published:

```bash
sudo apt install -y golang-go
git clone https://github.com/devgianlu/go-librespot.git
cd go-librespot
go build -o go-librespot ./cmd/daemon   # check the repo's own README for the exact build target — this may have moved
```

### 5.2 Configure it — ✅ done 2026-09-23

Create `~/go-librespot/config.yml`:

```yaml
device_name: WinampDeck
device_type: speaker

audio_backend: alsa
audio_device: plug:dmixer

zeroconf_enabled: true

server:
  enabled: true
  address: localhost
  port: 3678

mpris_enabled: false
```

- `audio_device: plug:dmixer` points it at the shared `dmix` device from step 5 — through ALSA's `plug` layer, not the bare `dmixer` name. The `dmixer` device in `/etc/asound.conf` fixes its rate at 48000, but Spotify's stream is natively 44.1kHz; opening it bare produced audibly sped-up/pitched-up playback on real hardware (confirmed 2026-09-23 — see [ADR 0004](adr/0004-audio-device-sharing.md)). `plug:` wraps any named ALSA PCM with automatic sample-rate/format conversion, so the client's real rate gets resampled to match the mixer transparently. Use `plug:dmixer` for mpv too (Phase 3) for the same reason — internet radio streams arrive at all kinds of rates.
- `zeroconf_enabled: true` is what lets any phone's Spotify app pick "WinampDeck" and hand over credentials directly — no OAuth flow to build ([ADR 0001](adr/0001-use-go-librespot-for-spotify-connect.md)).
- `server.address: localhost` keeps the REST/WebSocket API off the LAN — go-librespot's control API has no documented authentication, so it must never be reachable from outside the Pi itself.

Check go-librespot's own `config.yml.example`/README on whatever version you installed — field names may have shifted since this was researched.

> **Since Phase 12** it's `audio_device: plug:deck`, so the spectrum analyzer hears Spotify too ([Phase 12](#phase-12--real-spectrum-analyzer)). `install.sh` warns if it isn't.

### 5.3 Run it — ✅ done 2026-09-23

Use `tmux` (or `screen`) so it survives your SSH session disconnecting — a real systemd unit is Phase 10's job, not now:

go-librespot only reads `config.yml` from a **config directory** (default `~/.config/go-librespot`), set with the `--config_dir` flag — it does *not* accept a config file path as a plain positional argument (that gets silently ignored, leaving it running on defaults with the API server disabled). This CLI uses `pflag`, which requires a **double dash** for long flag names (single-dash is reserved for one-letter shorthands, e.g. `-c` for `--conf`) — `-config_dir` gets misparsed as `-c` plus a mangled value, not as this flag. Point `--config_dir` at the folder you just created `config.yml` in:

```bash
sudo apt install -y tmux
tmux new -s librespot
cd ~/go-librespot
./go-librespot --config_dir ~/go-librespot
# Ctrl+B then D to detach; `tmux attach -t librespot` to come back
```

### 5.4 Smoke-test control and metadata — ✅ done 2026-09-23

From your phone: open the Spotify app, tap the Connect/devices icon, and pick **WinampDeck**. Start playing something.

From the Pi (or another machine on the LAN if you SSH-tunnel, but simplest is directly on the Pi):

```bash
# Control — standing in for what the panel's buttons will eventually call:
curl -X POST http://localhost:3678/player/pause
curl -X POST http://localhost:3678/player/resume
curl -X POST http://localhost:3678/player/next
curl -X POST http://localhost:3678/player/prev

# Current state/metadata:
curl -s http://localhost:3678/status | python3 -m json.tool
```

You should hear the pause/resume/skip happen through the amp, and the phone's own Spotify UI should reflect it — confirming local control actually reaches the same Spirc/Connect session state the phone sees (this is the whole reason go-librespot was picked over mainline librespot — see [ADR 0001](adr/0001-use-go-librespot-for-spotify-connect.md)).

For the `/events` WebSocket stream (track changes, play/pause, shuffle/repeat), install a small WebSocket CLI client — `websocat` is the simplest:

```bash
# not packaged in apt on Raspberry Pi OS — grab the prebuilt binary instead
# (aarch64-unknown-linux-musl matches Raspberry Pi OS 64-bit)
curl -L -o ~/websocat https://github.com/vi/websocat/releases/latest/download/websocat.aarch64-unknown-linux-musl
chmod +x ~/websocat
~/websocat ws://localhost:3678/events
```

Change tracks, toggle shuffle/repeat from the phone, and confirm events stream through live.

### 5.5 Confirm the auto-switch signal — ✅ confirmed 2026-09-23

This is the trickiest part of the auto-switch logic (spec user story 11): the Deck must only treat Spotify activity as "switch me to Spotify" when it's playing *on the Deck itself*, not when you press Play on your phone's own speaker.

The spec's Implementation Decisions section anticipated needing to match a reported device ID against the Deck's own — but real hardware shows go-librespot already scopes this for you, more simply: with `websocat ws://localhost:3678/events` running,

1. Switching Spotify playback *away* from WinampDeck (picking the phone's own speaker in the Connect picker and pressing Play there) fires `{"type":"inactive","data":null}` followed by `{"type":"stopped",...}` on WinampDeck's own event stream — nothing here looks like "this Deck is playing."
2. Switching *back* to WinampDeck fires `{"type":"active","data":null}`, followed by the normal `will_play`/`metadata`/`playing` sequence resuming.

So the real `EngineClient` doesn't need to compare device IDs at all — it just needs to track the `active`/`inactive` events, which are already scoped to this Deck's own go-librespot instance. Worth revisiting that line in [spec.md](../.tracker/controller-v1/spec.md#implementation-decisions) once the C++ implementation gets here, since it's simpler than what was originally anticipated.

**Phase 2 exit criteria met when:** you've controlled go-librespot via REST like the panel eventually will, watched metadata/events flow over the WebSocket, and confirmed the `active`/`inactive` distinction above. **All three confirmed on real hardware 2026-09-23.**

---

## Phase 3 — mpv

**Goal**: spawn mpv, drive it over its JSON IPC socket the way the real `RadioClient` will, and sanity-check the `aid no`/`aid auto` mute mechanism from [ADR 0004](adr/0004-audio-device-sharing.md) — confirming plain `pause` leaves the audio device held open while deselecting the audio track actually releases it.

### 6.1 Install mpv — ✅ done 2026-09-23

```bash
sudo apt install -y mpv
```

### 6.2 Spawn it with its IPC socket enabled — ✅ done 2026-09-23

Check for a stale session before creating one — reusing a name that's already taken silently runs the following commands in your plain shell instead of inside tmux, which is exactly what happened with go-librespot in Phase 2 (you won't be able to detach, and `tmux new` will print `duplicate session: mpv`):

```bash
tmux ls
```

If `mpv` is already listed, clear it first: `tmux kill-session -t mpv`. Then start clean, and don't move to the next command until you've confirmed no "duplicate session" error:

```bash
tmux new -s mpv
```

Only once you're actually inside the new session:

```bash
mpv --idle --no-video --input-ipc-server=/tmp/mpv-socket --audio-device=alsa/plug:dmixer
# Ctrl+B then D to detach
```

`--idle` keeps it running with nothing loaded (mirroring how the real controller will spawn it once, for the Deck's whole uptime); `--audio-device=alsa/plug:dmixer` points it at the same shared `dmix` device go-librespot uses — through `plug`, not the bare `dmixer` name, so mismatched-rate radio streams get resampled correctly instead of playing back sped up (confirmed necessary with go-librespot in Phase 2 — see [ADR 0004](adr/0004-audio-device-sharing.md)).

### 6.3 Drive it over the socket — ✅ done 2026-09-23

From another SSH session:

```bash
# Tune a station (any real internet radio stream URL works, e.g. this one):
echo '{"command": ["loadfile", "https://streams.radiobob.de/ozzyosbourne/mp3-192"]}' | socat - /tmp/mpv-socket

# Check it's actually playing:
echo '{"command": ["get_property", "pause"]}' | socat - /tmp/mpv-socket

# Previous/Next in the spec map to loading a different station URL — nothing built-in here,
# this is purely "does loadfile/pause/stop work at all."
echo '{"command": ["set_property", "pause", true]}' | socat - /tmp/mpv-socket
echo '{"command": ["set_property", "pause", false]}' | socat - /tmp/mpv-socket
```

You should hear the stream start, pause, and resume through the amp.

### 6.4 Confirm the `aid no`/`aid auto` device-release behavior — ✅ confirmed 2026-09-23

This is the actual point of Phase 3 per the delivery plan — confirming the difference ADR 0004's research found between plain `pause` (keeps the ALSA device open) and deselecting the audio track (actually releases it):

```bash
# 1. Play something, then check the PCM's ALSA state while running:
cat /proc/asound/card0/pcm0p/sub0/status | grep state
# expect: state: RUNNING

# 2. Plain pause:
echo '{"command": ["set_property", "pause", true]}' | socat - /tmp/mpv-socket
cat /proc/asound/card0/pcm0p/sub0/status | grep state

# 3. Un-pause, then deselect the audio track instead — this should fully release the device:
echo '{"command": ["set_property", "pause", false]}' | socat - /tmp/mpv-socket
echo '{"command": ["set_property", "aid", "no"]}' | socat - /tmp/mpv-socket
cat /proc/asound/card0/pcm0p/sub0/status
# expect: no output, or an error reading the file — the PCM substream is gone, i.e. actually released

# 4. Reselect the audio track to resume:
echo '{"command": ["set_property", "aid", "auto"]}' | socat - /tmp/mpv-socket
cat /proc/asound/card0/pcm0p/sub0/status | grep state
# expect: state: RUNNING again
```

**Real-hardware result (2026-09-23), through the `plug:dmixer` device from Phase 3's setup:** step 2 showed `state: RUNNING`, not `PAUSED` — `dmix`/`plug` virtual devices don't support ALSA's hardware-pause capability the way a raw `hw:` device does, so mpv's ALSA driver never calls `snd_pcm_pause()` here; it just stops feeding new audio while leaving the substream open. That's a variant on what was originally expected (a raw-hw-device test would likely show `PAUSED`), but the distinction that actually matters is unaffected and fully confirmed: plain `pause` never releases the substream (`RUNNING` = still held open) while `aid no` closes it outright (`closed`) and `aid auto` reopens it. That confirms the [ADR 0004](adr/0004-audio-device-sharing.md) decision — the controller must always use `aid no`/`aid auto` to mute Radio, never plain `pause` alone, on this dmix-based setup.

### 6.5 Optional: run both Engines together as a first look at Phase 4 (superseded by [Phase 4](#phase-4--both-engines-sharing-the-hat) below)

Not required for Phase 3's exit criteria, but if go-librespot from Phase 2 is still running, this is a cheap early look at what Phase 4 will validate properly later: start Spotify playing, then start mpv playing a station too (both on `dmixer`), and confirm no `EBUSY` and no audio glitch. Then use go-librespot's `/player/pause` and mpv's `aid no`/`aid auto` to switch which one is actually audible a few times in a row.

**Phase 3 exit criteria met when:** mpv responds correctly to loadfile/pause/resume over IPC, and you've directly observed the `pause`-keeps-device-open vs. `aid no`-releases-device distinction on this board. **Confirmed 2026-09-23.**

---

## Phase 4 — both Engines sharing the HAT

**Goal**: run go-librespot and mpv side by side on `plug:dmixer` and switch Source repeatedly and rapidly, confirming no device-busy error and no audio glitch ([delivery plan](delivery-plan.md#phase-4--the-real-hifiberry-digi-pro-and-both-engines-sharing-it)). **Done 2026-09-25.**

### 7.1 Start both Engines with log files

```bash
tmux kill-session -t librespot 2>/dev/null; tmux kill-session -t mpv 2>/dev/null
tmux new -d -s librespot "cd ~/go-librespot && ./go-librespot --config_dir ~/go-librespot 2>&1 | tee ~/librespot.log"
tmux new -d -s mpv "mpv --idle --no-video --input-ipc-server=/tmp/mpv-socket --audio-device=alsa/plug:dmixer --log-file=$HOME/mpv.log"
```

Then start Spotify on WinampDeck from the phone, and load a Station. **Select the audio track before loading.** If `aid` was left at `no` (for example by the soak script's last step), mpv drops the new stream immediately (`No video or audio streams selected` in `mpv.log`), even though `loadfile` replies `success`:

```bash
echo '{"command": ["set_property", "aid", "auto"]}' | socat - /tmp/mpv-socket
echo '{"command": ["loadfile", "https://streams.radiobob.de/ozzyosbourne/mp3-192"]}' | socat - /tmp/mpv-socket
# both audible, mixed. Make Spotify the Source:
echo '{"command": ["set_property", "aid", "no"]}' | socat - /tmp/mpv-socket
```

### 7.2 The switching soak script

`~/switch-soak.sh <cycles> <seconds-per-source>` switches Source the way ADR 0004 decided: go-librespot through `pause`/`resume`, mpv through `aid auto`/`aid no`. Each switch mutes the outgoing Engine and then unmutes the incoming one. After every switch the script records both Engines' replies and the hardware PCM state, and it refuses to start if mpv has no Station loaded.

```bash
cat > ~/switch-soak.sh <<'EOF'
#!/usr/bin/env bash
# Usage: ./switch-soak.sh <cycles> <seconds-per-source>
N=${1:-20}; DWELL=${2:-3}
LS=http://localhost:3678; SOCK=/tmp/mpv-socket
LOG=~/soak-${N}x${DWELL}-$(date +%H%M%S).log
mpv() { echo "{\"command\": $1}" | socat - "$SOCK" | grep -o '"error":"[^"]*"'; }
mpv_idle() { echo '{"command": ["get_property","idle-active"]}' | socat - "$SOCK" | grep -o '"data":[a-z]*'; }
ls_post() { curl -s -o /dev/null -w '%{http_code}' -X POST "$LS/player/$1"; }
ls_paused() { curl -s "$LS/status" | python3 -c 'import sys,json;d=json.load(sys.stdin);print("paused" if d.get("paused") else ("stopped" if d.get("stopped") else "playing"))' 2>/dev/null || echo "status-err"; }
hw() { head -1 /proc/asound/card0/pcm0p/sub0/status 2>/dev/null | tr -d ' ' || echo gone; }
[[ $(mpv_idle) == '"data":false' ]] || { echo "ABORT: mpv has no station loaded - loadfile first"; exit 1; }
bad=0; silent=0
for i in $(seq 1 "$N"); do
  a=$(ls_post pause); b=$(mpv '["set_property","aid","auto"]')          # -> Radio
  sleep "$DWELL"
  h=$(hw); echo "$i RADIO   ls_pause=$a mpv_aid=$b ls=$(ls_paused) hw=$h" | tee -a "$LOG"
  [[ $a == 2* && $b == *success* ]] || bad=$((bad+1)); [[ $h == *RUNNING* ]] || silent=$((silent+1))
  c=$(mpv '["set_property","aid","no"]'); d=$(ls_post resume)          # -> Spotify
  sleep "$DWELL"
  h=$(hw); echo "$i SPOTIFY mpv_aid=$c ls_resume=$d ls=$(ls_paused) hw=$h" | tee -a "$LOG"
  [[ $c == *success* && $d == 2* ]] || bad=$((bad+1)); [[ $h == *RUNNING* ]] || silent=$((silent+1))
done
echo "DONE: $N cycles, dwell ${DWELL}s, failed commands: $bad, device-not-running: $silent, log: $LOG" | tee -a "$LOG"
EOF
chmod +x ~/switch-soak.sh

~/switch-soak.sh 10 5 && ~/switch-soak.sh 30 1 && ~/switch-soak.sh 50 0.3
```

Afterwards, check the logs. Note that the pattern `err` also matches inside "hifib**err**y", so filter `mpv.log` by log level instead:

```bash
grep -iE "busy|xrun|underrun|underflow" ~/librespot.log ~/mpv.log
grep -E "\]\[(e|w|f)\]" ~/mpv.log | tail -20
dmesg | grep -iE "snd|hifiberry|i2s|xrun" | tail -20
vcgencmd get_throttled
```

### 7.3 Results (2026-09-25)

- **Mixing:** both Engines audible at the same time, no `EBUSY`.
- **Soak:** 90 switches (10×5s, 30×1s, 50×0.3s), 0 failed commands, hardware PCM `RUNNING` after every switch, no busy/XRUN/underrun in either log, `throttled=0x0`. Switching was audibly smooth with no clicks, and Radio came back with no delay, resuming where it was muted rather than at the live position.
- **Long mute:** after a mute of a few minutes, the station's server had dropped the connection (`tls: IO error: End of file` / `Stream ends prematurely` in `mpv.log`), so `aid auto` brought back silence (`demuxer-cache-state` `eof: true`, PCM `closed`, yet `idle-active: false`). Switching to Radio in the controller therefore needs a re-`loadfile`. How long a mute a stream survives is still unmeasured.
- **`dmesg`:** some `bcm2835-i2s ... FIFO clear timed out: no PCM clock` warnings, only when the last client released the device in an odd state (an Engine killed mid-play, a soak run with no Station loaded). Nothing audible. Treated as harmless; see [ADR 0004](adr/0004-audio-device-sharing.md).
- **Network:** Wi-Fi dropped partway through (`wpa_supplicant: wlan0: Failed to initiate sched scan`, NetworkManager `link timed out`, no reconnect). The Pi stayed up and both Engines kept running, but it was unreachable until Ethernet was plugged in (new DHCP address). The rest ran over Ethernet with `sudo nmcli radio wifi off`. Turn Wi-Fi back on with `sudo nmcli radio wifi on`.

---

## Phase 5 — buttons and LEDs

**Goal** ([delivery plan](delivery-plan.md#phase-5--buttons-and-leds-can-happen-in-parallel-with-24)): the real `HardwareIO` drives the 8 buttons and 2 LEDs through the MCP23017, and every button and LED does exactly what the Phase 1 tests say. This is the first time the C++ code runs on the Pi, so this section also covers getting the repo onto the Pi and building it there.

The tool for this phase is `winampdeck-panel-test`. It has two modes:

- **Buttons mode** (no arguments) checks the wiring. It prints every press and release, and Shuffle and Repeat toggle their own LED.
- **Controller mode** (`--controller`) runs the real `PlayerController` on the real buttons and LEDs. The Engines are simulated and print the commands they receive. This is the phase's actual exit criterion.

Neither mode touches go-librespot or mpv, and Safe Shutdown is only printed, never carried out.

### 8.1 Check the MCP23017 answers on I2C

With the MCP23017 and both perfo boards connected per [wiring.md](wiring.md#mcp23017-wiring):

```bash
i2cdetect -y 1
# expect: 20 (the MCP23017) and UU at 3b (the WM8804, as before)
```

If `20` is missing, don't go further. Check VDD/GND, SDA→pin 3, SCL→pin 5, A0/A1/A2 to GND, and RESET pulled up to 3.3V through 10kΩ. A floating RESET keeps the chip silent.

### 8.2 Give the Pi an SSH key for GitHub

Do this once. It lets the Pi clone and pull the repo over SSH (and push, if you ever commit from the Pi).

1. Generate a key on the Pi. Press Enter to accept the default file. A passphrase is optional; with an empty one, `git pull` never prompts.
   ```bash
   ssh-keygen -t ed25519 -C "winampdeck-pi"
   ```
2. Print the public half and copy the whole line (it starts with `ssh-ed25519`):
   ```bash
   cat ~/.ssh/id_ed25519.pub
   ```
3. On GitHub: your avatar → **Settings** → **SSH and GPG keys** → **New SSH key**. Title: `winampdeck-pi`, key type: **Authentication Key**. Paste the line and save.

   Alternative: if the Pi should only ever *read* this one repo, add the key as a **deploy key** under the repo's **Settings** → **Deploy keys** instead (leave "Allow write access" unticked). It can then clone and pull WinampDeck and nothing else.
4. Test it:
   ```bash
   ssh -T git@github.com
   ```
   The first time, it asks you to confirm GitHub's host key. The ED25519 fingerprint should be `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU` ([GitHub's published fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)). Type `yes`. Expect: `Hi DrMboga! You've successfully authenticated, but GitHub does not provide shell access.`
5. Only if you'll commit from the Pi, set your identity:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

### 8.3 Install the build tools and pigpio

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build git
grep VERSION_CODENAME /etc/os-release
```

pigpio is packaged in Raspberry Pi OS **Bookworm**, but was dropped in **Trixie**:

- **Bookworm:**
  ```bash
  sudo apt install -y libpigpio-dev
  ```
- **Trixie:** build it from source. It installs into `/usr/local`, which CMake searches by default:
  ```bash
  git clone https://github.com/joan2937/pigpio.git ~/pigpio-src
  cd ~/pigpio-src && make -j2
  sudo make install
  sudo ldconfig
  cd ~
  ```
  `sudo make install` is expected to fail at the end with `ModuleNotFoundError: No module named 'distutils'` / `make: *** [Makefile:107: install] Error 1`. That's pigpio's Python bindings: `distutils` was removed from Python 3.12+. The C library, headers and tools are already installed by then, and only the man pages and the `ldconfig` it would have run are skipped, which is why `ldconfig` is run separately above. Confirm the parts the controller needs are there:
  ```bash
  ls /usr/local/include/pigpio.h /usr/local/lib/libpigpio.so*
  # expect: pigpio.h, libpigpio.so, libpigpio.so.1
  ```

The controller uses pigpio as a library, which needs exclusive access to the GPIO hardware. The `pigpiod` daemon must not run at the same time. If it's installed, stop and disable it:

```bash
systemctl is-active pigpiod && sudo systemctl disable --now pigpiod
```

### 8.4 Clone and build

```bash
cd ~
git clone git@github.com:DrMboga/WinampDeck.git
cd WinampDeck
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo -DWINAMPDECK_WITH_PIGPIO=ON
cmake --build build -j1
ctest --test-dir build --output-on-failure
```

- The first `cmake` downloads the pinned header-only dependencies and GoogleTest, so it needs internet access.
- `-j1` matters. With 1GB of RAM, even two compiles at once ran the Pi 3 out of memory (`c++: fatal error: Killed signal terminated program cc1plus` on `dependencies_test.cpp`, 2026-09-30). One at a time works. If a build is killed partway, re-running the same command carries on from where it stopped.
- To try the panel sooner, `cmake --build build -j1 --target winampdeck-panel-test` builds only the bring-up tool and skips the heavy test files.
- `ctest` runs the same unit tests CI runs, now on the Pi's own compiler.

To pick up new commits later:

```bash
cd ~/WinampDeck && git pull && cmake --build build -j1
```

### 8.5 Buttons mode — check the wiring

pigpio maps the SoC's registers directly, so it needs root:

```bash
sudo ./build/src/winampdeck-panel-test
```

Both LEDs blink once, then every press prints a line:

```
Buttons mode. Blinking both LEDs...
Press any button; Shuffle and Repeat toggle their LEDs. Ctrl+C quits.
pressed  Shuffle
  Shuffle LED on
released Shuffle (held 143 ms)
```

Go through this checklist:

- [ ] Both LEDs blinked at startup.
- [ ] Each of the 8 buttons prints its **own** name: Previous, Stop, Pause, Play, Next, Eject, Shuffle, Repeat. A wrong name means that button's wire is on the wrong MCP23017 pin. Compare with [wiring.md](wiring.md#buttons-on-perfo-boards).
- [ ] Each press prints exactly **one** `pressed` and one `released`, even when you tap quickly or press hard. Doubled lines mean contact bounce is getting through the 20ms debounce.
- [ ] Shuffle toggles the Shuffle LED and Repeat toggles the Repeat LED, not the other way round.
- [ ] Holding Eject for about 3 seconds reports `held` ≈ 3000 ms. That's the timing the Eject long press will rely on.
- [ ] Pressing two buttons together reports both.
- [ ] Ctrl+C prints `Bye.` and both LEDs go off.

**Troubleshooting**

- `pigpio failed to start`: run it with `sudo`, and check that `pigpiod` isn't running (8.3).
- `MCP23017 at 0x20 didn't answer`: go back to 8.1.
- LEDs work but no button ever prints anything: the interrupt line isn't arriving. Check the MCP23017's `ITB/ITA` pin → GPIO27 (physical pin 13). To check the buttons without the interrupt, run the tool once and quit it, which leaves the pull-ups configured. Then hold a button and read port A directly:
  ```bash
  i2cget -y 1 0x20 0x12   # 0xff with nothing pressed; a cleared bit per held button
  ```
- Everything works once and then stops responding: note exactly what you pressed and report it. The interrupt line is probably stuck low.

### 8.6 Controller mode — the Phase 5 exit criterion

```bash
sudo ./build/src/winampdeck-panel-test --controller
```

Now each press is followed by what `PlayerController` did about it. That includes Engine commands, LED changes, and what the LCD and TFT would show (Phases 6–7 put those on the real displays):

```
pressed  Eject
released Eject
  LCD: Spotify
  TFT: Now Playing, Spotify, stopped
```

The Spotify stand-in echoes each command back as go-librespot would report it. So `shuffle on` is followed a moment later by the Shuffle LED turning on, because LEDs follow the Engine's reported state, not the button. The three Stations are placeholders.

Walk through this checklist in order:

- [ ] **Stopped at startup.** Every button except Eject prints only `pressed`/`released`, and nothing else happens.
- [ ] **Eject (short) → Spotify.** LCD: `Spotify`.
- [ ] **Spotify buttons.** Play, Pause, Next and Previous each print their `Spotify:` command. Stop does nothing.
- [ ] **Spotify Shuffle/Repeat.** Shuffle prints `shuffle on`, then the Shuffle LED turns on. Pressing it again turns it off. Repeat works the same with the Repeat LED. Leave one of them on for the next step.
- [ ] **Eject → Internet Radio.** `Spotify: pause` (only if you'd pressed Play), `Radio: unmute`, `Radio: tune Station One`, LCD `Station One`. **Both LEDs go off**, because Shuffle has no LED in Radio.
- [ ] **Radio buttons.** Next/Previous tune the adjacent Station and wrap around the ends. Shuffle tunes a random *other* Station, and its LED stays off. Pause/Play print `Radio: pause`/`resume`.
- [ ] **Station List.** Repeat opens it: Repeat LED on, TFT `Station List`. Next/Previous move the highlight without tuning anything. Play tunes the highlighted Station and closes the list (LED off). Opening it again and pressing Repeat closes it without tuning.
- [ ] **Eject → back to Spotify.** `Radio: mute`, and the Shuffle/Repeat LEDs come back as you left them in Spotify.
- [ ] **Eject held ~2s.** At the 2-second mark, *while still held*, the LCD shows `Shutting down` and `System: Safe Shutdown (not carried out by the panel test)` prints. After that, every button is ignored. Ctrl+C to quit.

### 8.7 Check the buttons don't disturb audio

pigpio normally paces its GPIO sampling with the SoC's PCM block, which is the I2S interface the HAT plays through. `PigpioSession` switches it to the PWM block instead. To confirm that on the real board, start the Engines as in [7.1](#71-start-both-engines-with-log-files), play Spotify on the Deck from your phone, and run either panel-test mode for a minute or two while pressing buttons. Expect no dropouts or clicks, and nothing new in:

```bash
dmesg | grep -iE "snd|hifiberry|i2s" | tail
```

Note that the panel test doesn't control the Engines, so the music keeps playing no matter which buttons you press.

### 8.8 Results (2026-09-30)

Run on Raspberry Pi OS **Trixie** (64-bit), with pigpio built from source (8.3).

- **Build:** `-j2` ran out of memory compiling `dependencies_test.cpp` (`cc1plus` killed); `-j1` built everything, and all 80 tests passed on the Pi. 8.4 now uses `-j1`.
- **Buttons mode:** all 8 buttons reported their own names, with exactly one `pressed`/`released` per press, so no bounce got through the debounce. Shuffle and Repeat toggled their own LEDs. A 4-second Eject hold measured `4044 ms`.
- **Controller mode:** every item on the 8.6 checklist behaved as the Phase 1 tests specify:
  - Stopped ignores everything but Eject.
  - Spotify's Play/Pause/Next/Previous each sent their command, Stop did nothing, and the Shuffle/Repeat LEDs followed the Engine's reported state.
  - Switching to Radio paused Spotify, tuned the first Station and turned both LEDs off.
  - Next/Previous wrapped around the Stations, and Shuffle tuned a different Station with its LED staying off.
  - The Station List opened and closed with Repeat. Play re-tuned only when the highlight differed from the tuned Station, and Shuffle was ignored inside the list.
  - Returning to Spotify resumed it and restored its LEDs.
  - Holding Eject fired Safe Shutdown at the 2s mark while still held. Every button was ignored afterwards.
  - Radio Pause/Play weren't pressed on the panel; the unit tests cover them.
- **Audio (8.7):** with Spotify playing through the HAT, a few minutes of the panel test and button presses caused no dropouts or clicks, and `dmesg` showed nothing new beyond boot-time lines. Pacing pigpio off PWM instead of PCM keeps it clear of I2S.
- **Known artifact of the stand-in:** the TFT line shows Spotify as `stopped` even after Play, because the stand-in never reports the Deck as the active Connect device. That's where the TFT gets play status from. It goes away with the real `EngineClient`.

## Phase 6 — TFT

**Goal** ([delivery plan](delivery-plan.md#phase-6--tft)): the ST7735 shows `PlayerController`'s screens, Now Playing and the Station List, correctly and promptly for both Sources. The tool is `winampdeck-panel-test` again, with two new things:

- **TFT mode** (`--tft`) draws a test pattern for checking the panel's orientation, colour order and edges. After 10 seconds it cycles through the real screens. It doesn't use the buttons.
- **Controller mode** (`--controller`) now draws on the real TFT, with the 60 Stations from `data/stations.csv`. The Spotify stand-in connects on the first Play and plays three demo tracks with real album covers. That needs internet access, and without it the screen shows a placeholder instead of the cover.

Both modes take the same TFT options:

| Option | Default | What it's for |
|---|---|---|
| `--madctl 0xNN` | `0xA0` | Rotation, mirroring and colour order (the ST7735's MADCTL register) |
| `--offset COL,ROW` | `1,2` | Where the visible area starts in the controller's memory |
| `--spi-hz N` | `16000000` | SPI clock |
| `--brightness N` | `255` | Backlight, 0–255 |
| `--data DIR` | `data` | Where `stations.csv` and `logos/` are |

Run the tool from the repo root so `data` is found.

### 9.1 Before powering on

Wire the TFT per [wiring.md](wiring.md#st7735-tft-wiring). Check that **LEDA goes to GPIO12, not 5V**, because 5V can damage the screen.

SPI doesn't need enabling in `config.txt`. pigpio drives the SPI0 block's registers itself, the same way it drives I2C, so leave `dtparam=spi=on` commented out and the kernel's SPI driver won't claim the pins.

### 9.2 Build

```bash
cd ~/WinampDeck && git pull
cmake --build build -j1 --target winampdeck-panel-test   # the tool first
cmake --build build -j1 && ctest --test-dir build --output-on-failure
```

The build re-runs CMake, which downloads the new stb_image dependency, so the Pi needs internet access for it.

### 9.3 TFT mode: orientation, colours, edges

```bash
sudo ./build/src/winampdeck-panel-test --tft
```

The backlight comes on and the test pattern appears. The console prints how long a full-screen write took.

- [ ] **Orientation.** `TOP LEFT` reads normally in the top-left corner, and `BOTTOM RIGHT` in the bottom right. If not, try the other landscape values in turn: `--madctl 0x60` (rotated 180° from the default), then `0x20` and `0xE0` (the two mirror images).
- [ ] **Colours.** The bars read RED, GREEN and BLUE in those colours. If red and blue are swapped, add `0x08` to whichever `--madctl` value was right (`0xA0` → `0xA8`).
- [ ] **Edges.** The white frame is visible on all four edges, with no stray line of noise along any edge. If an edge is missing or noisy, the visible area is offset. Try `--offset 1,2` or `--offset 2,1`, which are common for 128×160 ST7735 modules.
- [ ] **Speed.** A full-screen write takes about 20–30ms at the default 16MHz. If any pixels are garbled, retry with `--spi-hz 8000000`. If everything is clean, try `24000000` and `32000000` and keep the fastest that stays clean. pigpio derives the clock from the Pi 3's core clock, which changes with load, so leave some margin.
- [ ] **The real screens**, one every 6 seconds after the first 10 seconds:
  - Stopped: `WINAMP` placeholder, `Press Eject to start`.
  - Spotify: the *Discovery* cover, clock running from 1:15, spectrum moving, progress bar.
  - Radio: the first Station's logo, with the stream title scrolling.
  - Station List: logo thumbnails, with the 4th Station highlighted in blue.
- [ ] Ctrl+C turns the backlight off and blanks the screen.

Note the `--madctl`, `--offset` and `--spi-hz` values that worked. They become the defaults in `St7735::Config`, so these flags won't be needed afterwards.

### 9.4 Controller mode: the Phase 6 exit criterion

```bash
sudo ./build/src/winampdeck-panel-test --controller   # plus any TFT options from 9.3
```

The panel test doesn't talk to go-librespot. Its Spotify is a stand-in that only reacts to the panel's buttons, so Spotify playing from your phone won't show on the TFT. Press **Play on the panel** to see the Spotify screens. Showing real Spotify playback needs the real `EngineClient`, which isn't written yet.

Walk through this checklist in order:

- [ ] **Stopped at startup:** `WINAMP` placeholder, stop indicator, `Press Eject to start`.
- [ ] **Eject → Spotify:** `SPOTIFY` placeholder, `Connect from Spotify app`.
- [ ] **Play:** the stand-in connects. Within a second or two the *Discovery* cover replaces the placeholder. The artist and title show, the clock counts up from 0:00, the spectrum moves and the progress bar fills.
- [ ] **Pause:** pause indicator. The clock freezes and blinks, and the spectrum falls to nothing.
- [ ] **Next/Previous:** the cover and text change. The long *Get Lucky* title scrolls after a moment. Going back to a track seen before shows its cover immediately, because covers are cached.
- [ ] **Eject → Radio:** the first Station's logo and name, with the clock from 0:00.
- [ ] **Next/Previous/Shuffle:** the logo and name follow the tuned Station, and the clock restarts at 0:00 each time.
- [ ] **Repeat:** the Station List opens with the tuned Station highlighted. Next/Previous move the highlight, the list scrolls to keep it in the middle row, and a long highlighted name scrolls. Play tunes it and returns to Now Playing. Repeat closes the list without tuning.
- [ ] **Promptness:** every press shows on the screen without noticeable lag, including fast repeated Next presses in the Station List.
- [ ] **Eject held ~2s:** `Shutting down` on the LCD line of the console. The TFT stays on its last screen.

### 9.5 Check the TFT doesn't disturb audio

As in [8.7](#87-check-the-buttons-dont-disturb-audio): start the Engines, play Spotify on the Deck from your phone, and leave `--tft` cycling through its screens for a few minutes. The spectrum animates the whole time, so SPI and the backlight PWM are busy throughout. Expect no dropouts or clicks, and nothing new in `dmesg | grep -iE "snd|hifiberry|i2s" | tail`. Also check `top`: the panel test should use only a few percent CPU while animating.

### 9.6 Results

**9.3, TFT mode (2026-10-01).** Run with the module on a breadboard, with no options, so with the defaults at the time: `--madctl 0x60`, `--offset 0,0`, 16MHz SPI.
- Orientation, colour order and all four edges were right first time, so no offset is needed.
- All four real screens drew correctly: the Stopped placeholder; Spotify with the *Discovery* cover downloaded and converted on the Pi, the clock, the spectrum and the progress bar; Radio with the Station logo and the scrolling Cyrillic stream title; and the Station List with thumbnails, highlight and scrollbar.
- The module will be mounted in the panel the other way round from the breadboard. So the default MADCTL is now `0xA0`, the same picture turned 180°, and the checks above were run before that change.

**9.4, controller mode (2026-10-01).** Same build and settings as 9.3.
- The buttons drove `PlayerController`, and the TFT followed each step:
  - Stopped: `WINAMP` placeholder and `Press Eject to start`.
  - Eject to Spotify: `SPOTIFY` placeholder and `Connect from Spotify app`.
  - Eject to Radio: the first Station's logo, the clock from 0:00 and the spectrum.
  - The Station List opened at the tuned Station. Next/Previous moved the highlight, and the tuned Station stayed in white.
  - Play tuned the highlighted Station (*RA Symphonic Rock*) and returned to Now Playing with its logo and the clock restarted.
- Spotify stayed on `Connect from Spotify app` although the real go-librespot was playing from a phone. That's expected: the panel test's Spotify is a stand-in that only reacts to the panel's Play button, which wasn't pressed. The stand-in's demo tracks weren't looked at, but the same Now Playing drawing, with a downloaded cover, was seen in 9.3's demo cycle.
- With the console Radio stand-in, no stream title arrives, so line 2 stays empty for Radio. That's expected here; the real `RadioClient` will supply it.

**9.5, audio.** The real go-librespot played Spotify through the HAT throughout 9.4, unaffected by the stand-in. The sound stayed smooth while the TFT animated the Radio screens and redrew the Station List.

**After the results above (2026-10-01):**
- **Rotation:** rebuilt with the new 180° default (`0xA0`), and the screen reads the right way up as the module will sit in the panel. No `--madctl`, `--offset` or `--spi-hz` flags are needed any more.
- **Backlight:** at the default brightness (255) the PWM is fully on, so that's the most GPIO12 can give. For comparison, LEDA was moved straight to 3.3V. That was visibly brighter, because a GPIO pin can only supply a few mA (8mA at the default drive setting) and that limits the backlight current. Even so, the GPIO12 PWM brightness looked better, so LEDA stays on GPIO12, with no transistor. See [wiring.md](wiring.md#st7735-tft-wiring).

**Replacement 1.8" TFT (2026-10-28).** The 1.77" module was replaced by AZ-Delivery's 1.8" one ([wiring.md](wiring.md#st7735-tft-wiring)). With the old defaults it showed a noisy column on the right edge and two noisy rows along the bottom, with the picture shifted by the same amount. `--offset 1,2` fixed both: the white frame reaches all four edges, the colours are right at `0xA0`, and Now Playing (both Sources) and the Station List look clean. `1,2` is now the default.

## Phase 7 — LCD

**Goal** ([delivery plan](delivery-plan.md#phase-7--lcd)): the HD44780 shows `PlayerController`'s LCD text on its first row, the only one the panel's slot shows, scrolling text that doesn't fit at the configured speed. The tool is `winampdeck-panel-test` again:

- **LCD mode** (`--lcd`) first shows a few characters from the LCD's character ROM, to tell which ROM it has. After 8 seconds it cycles through sample texts: short, scrolling, German and Cyrillic. It doesn't use the buttons or the TFT.
- **Controller mode** (`--controller`) now drives the real LCD as well, and still prints each new LCD text to the console.

Both take `--lcd-scroll-ms N`, the time per scroll step (default 300). Phase 8 moves it to the config file.

What the LCD can show: its A00 ROM is ASCII plus Japanese katakana. `ä ö ü ß ñ ° µ` use the ROM's own characters, `Ä Ö Ü` become `Ae Oe Ue`, and Cyrillic is transliterated (`Кино` → `Kino`). Other accented letters lose their accent, and anything else shows as `?`.

### 10.1 Before powering on — ✅ done 2026-10-02

Wire the backpack through the TXS0108E per [wiring.md](wiring.md#lcd-backpack-wiring). With the Pi up, check that I2C still works:

```bash
i2cdetect -y 1                 # 20 (MCP23017), 27 (LCD backpack), UU at 3b (WM8804)
i2cset -y 1 0x20 0x0C 0xff     # MCP23017 pull-ups on: after power-up only the tool sets them
i2cget -y 1 0x20 0x12          # 0xff, with a cleared bit per held button
i2cset -y 1 0x27 0x00          # LCD backlight off...
i2cset -y 1 0x27 0x08          # ...and on again: writes get through the shifter
```

Then set the contrast pot so that a row of solid blocks shows on line 1. That's how an HD44780 that's powered but not yet initialised looks.

### 10.2 Build

```bash
cd ~/WinampDeck && git pull
cmake --build build -j1 --target winampdeck-panel-test   # the tool first
cmake --build build -j1 && ctest --test-dir build --output-on-failure
```

### 10.3 LCD mode: ROM, text, scrolling

```bash
sudo ./build/src/winampdeck-panel-test --lcd
```

- [ ] **Initialisation.** The blocks disappear and line 2 is blank.
- [ ] **ROM.** Line 1 reads `ROM: äöüß° アイウ`, which means the A00 ROM. If it reads `ROM: áïõâß ±²³`, the module has the European A02 ROM. Note which one, because A02 can show Cyrillic as itself.
- [ ] **The samples**, after 8 seconds:
  - `Spotify`: still, no scrolling.
  - `Daft Punk - One More Time`: still for 1.5s, then scrolls one character per step, and comes round again after `  ***  `.
  - `Herbert Grönemeyer - Männer`: `ö` and `ä` with their dots.
  - `Kino - Gruppa krovi`.
  - A long Radio line, scrolling all the way round.
  - `Shutting down`.
- [ ] **Speed.** 300ms per step should be readable. If it looks smeared, try `--lcd-scroll-ms 400`; if it feels slow, try `200`. Note the value you prefer, because it becomes the default.
- [ ] Ctrl+C clears the LCD and turns its backlight off.

**Troubleshooting**

- `LCD backpack at 0x27 didn't answer`: go back to 10.1.
- The backlight stays on but the blocks never go away, or the characters are garbage: the controller didn't take the 4-bit setup. Note what you see and report it.
- The text is right but faint, or the blocks are back: turn the contrast pot. It changes with the supply voltage, so set it with the Pi powered as it will be.

### 10.4 Controller mode: the Phase 7 exit criterion

```bash
sudo ./build/src/winampdeck-panel-test --controller
```

- [ ] **Stopped at startup:** the LCD is blank.
- [ ] **Eject → Spotify:** `Spotify`.
- [ ] **Play:** `Daft Punk - One More Time`, scrolling.
- [ ] **Next:** `Daft Punk - Get Lucky (feat. ...`, which starts again from the beginning, with the pause, and scrolls.
- [ ] **Eject → Radio:** the tuned Station's name. Next/Previous change it with each Station.
- [ ] **Station List:** opening and moving through it doesn't change the LCD. It keeps showing the tuned Station until Play tunes another one.
- [ ] **Eject held ~2s:** `Shutting down`, at the 2-second mark, while still held.
- [ ] The console's `LCD:` lines match the LCD each time.

### 10.5 Check the LCD doesn't disturb the buttons or audio

The LCD shares I2C1 with the MCP23017. Leave a long line scrolling in controller mode while pressing buttons, and check that every press still registers promptly. Then, as in [8.7](#87-check-the-buttons-dont-disturb-audio), play Spotify from your phone while the LCD scrolls. Expect no dropouts or clicks, and nothing new in `dmesg | grep -iE "snd|hifiberry|i2s" | tail`.

### 10.6 Results

**10.1, wiring (2026-10-02).** `i2cdetect -y 1` listed `20`, `27` and `UU` at `3b`, so the level shifter didn't disturb the shared bus. With its pull-ups set by hand, the MCP23017 read `0xff` idle, `0xdf` with Pause held and `0xbf` with Play held. Writing `0x00` and `0x08` to the backpack turned the backlight off and on, so writes get through the shifter. Without the pull-ups, right after power-up, the port read random values (`0x00`, `0x17`). That's expected: only the tool sets them.

**10.2, build.** The full build and all 150 tests passed on the Pi. One new `LcdView` test failed on the first run. The fault was in the test: it expected two scroll steps from one `ManualScheduler::advance()`, which only gives one. The test was fixed, and the view wasn't changed.

**10.3, LCD mode.** Everything as listed: the controller initialised, and the ROM check showed A00, the Japanese ROM. All the samples displayed correctly, including the ROM's `ö`/`ä` and the transliterated Cyrillic. Long lines scrolled and came round after `  ***  `, and Ctrl+C cleared the LCD. The default 300ms scroll step was kept.

**10.4, controller mode.** `PlayerController` drove the real buttons, LEDs, TFT and LCD together. Both displays showed the right information for each step, and every button press was handled correctly.

**10.5, buttons and audio.** The buttons stayed responsive with the LCD on the shared bus (10.4). Controller mode was run with both displays active while the real go-librespot played Spotify from a phone through the HAT, and the sound stayed smooth throughout. `dmesg | grep -iE "snd|hifiberry|i2s"` showed only the two boot-time lines, the kernel command line and `snd_bcm2835`'s usual staging-driver notice, and no audio errors since.

**Decisions:**
- **Cyrillic stays transliterated.** A00 has no Cyrillic. Drawing it with the HD44780's 8 user-defined characters, using the TFT font's glyphs, was considered and turned down. Lowercase Russian often needs more than 8 different custom letters in a 16-character window, so some letters would still fall back. Transliteration is predictable. Another way to get real Cyrillic would be a 1602 module with a Cyrillic ROM.
- **Backlight brightness is set in hardware.** The PCF8574 can only switch the backlight on or off. To dim it, replace the backpack's backlight jumper with a resistor or a trimmer pot, set by eye with the LCD behind the panel's slot. Done 2026-10-03: a 220Ω resistor is soldered in place of the jumper ([wiring.md](wiring.md#lcd-backpack-wiring)).

## Phase 8 — config files and the real controller

**Goal** ([delivery plan](delivery-plan.md#phase-8--config-file-and-stationscsv)): the `winampdeck` binary runs `PlayerController` on the real panel with the real Engines, reading its settings and Stations from `/etc/winampdeck/` ([ADR 0006](adr/0006-config-files-and-engine-processes.md)). Editing a file and restarting the controller changes what it does. This is also the first time the real `EngineClient` and `RadioClient` run, so it closes the exit criteria Phases 2 and 3 left open.

The controller connects to go-librespot on `localhost:3678` and to mpv's socket (`--mpv-socket`, default `/tmp/mpv-socket`). It doesn't start either one; until Phase 10 they run in tmux as in Phase 4. Either Engine can start before or after the controller, and either can be restarted, because the controller keeps retrying.

**Network (2026-10-02):** Wi-Fi kept dropping, so the Pi now runs on Ethernet only, with Wi-Fi turned off in firmware: `dtoverlay=disable-wifi` in `/boot/firmware/config.txt`. To bring it back, remove that line and reboot. The router gives it the name `WinampDeck`, so `ssh pi@WinampDeck` works from the PC, with key authentication.

### 11.1 Build on the PC and deploy

The Pi no longer builds the code. On 2026-10-02 it ran out of memory compiling the controller: `go_librespot_client.cpp` peaked at 1.28 GB and the compiler was killed. The file has been split since then, but even a build that fits takes the Pi a long time. Since 2026-10-03 the PC cross-builds in Docker and copies the binaries over.

On the PC, from the repo root, in Git Bash, with Docker Desktop running:

```bash
tools/deploy-pi.sh
```

It does three things:
1. **Runs the unit tests** natively in the container, the same suite as CI. `--skip-tests` leaves this out.
2. **Cross-builds** `winampdeck` and `winampdeck-panel-test` for aarch64, into `build-pi/`. `--no-deploy` stops here.
3. **Copies** the binaries, `data/` and a `VERSION` file (the commit, plus `+uncommitted` if the tree had changes) to `~/winampdeck-deploy/` on `pi@WinampDeck`. A different `USER@HOST` can be given as an argument.

The first run builds the Docker image ([tools/cross/Dockerfile](../tools/cross/Dockerfile)), which takes a few minutes. A full build after that takes a minute or two, and later ones only rebuild what changed.

The container is Debian Trixie, like the Pi's Raspberry Pi OS Trixie, so both have GCC 14.2 and glibc 2.41. pigpio is cross-built in the image from the commit the Pi's copy was built from (`c33738a`), only to link against. On the Pi the binaries load its own `/usr/local/lib/libpigpio.so.1`.

The deploy script changes nothing outside `~/winampdeck-deploy/`, because `sudo` on the Pi asks for a password. Installing into `/etc/winampdeck` is 11.2, by hand.

Building on the Pi (`git pull` and `cmake --build build -j1`, as in [8.4](#84-clone-and-build)) still works as a fallback, but the full build includes `dependencies_test.cpp`, which needs about 1.28 GB and may be killed.

### 11.2 Install the files

On the Pi. Copy the shipped files into `/etc/winampdeck/`. `-n` never overwrites, so running this again after a later deploy leaves your edits alone:

```bash
cd ~/winampdeck-deploy
sudo mkdir -p /etc/winampdeck
sudo cp -n data/config.json data/stations.csv /etc/winampdeck/
sudo cp -rn data/logos /etc/winampdeck/
ls /etc/winampdeck /etc/winampdeck/logos | head
```

### 11.3 Start the Engines

As in [7.1](#71-start-both-engines-with-log-files):

```bash
tmux kill-session -t librespot 2>/dev/null; tmux kill-session -t mpv 2>/dev/null
tmux new -d -s librespot "cd ~/go-librespot && ./go-librespot --config_dir ~/go-librespot 2>&1 | tee ~/librespot.log"
tmux new -d -s mpv "mpv --idle --no-video --input-ipc-server=/tmp/mpv-socket --audio-device=alsa/plug:dmixer --log-file=$HOME/mpv.log"
```

### 11.4 Run the controller

```bash
sudo ~/winampdeck-deploy/winampdeck
```

It prints one line with what it read, such as `60 Stations, TFT brightness 100%, LCD scroll step 300ms`, then `go-librespot: connected` and `mpv: connected to /tmp/mpv-socket`. Ctrl+C stops it and switches the panel off.

- [ ] **Startup:** Stopped. The TFT shows the `WINAMP` placeholder, and the LCD is blank.
- [ ] **Auto-switch:** pick WinampDeck in the Spotify app and play. The Deck switches to Spotify by itself. The real cover, artist and title show, the clock follows the song, and the LCD scrolls `Artist - Title`.
- [ ] **Spotify buttons:** Pause, Play, Next and Previous act on the real playback, and the phone's Spotify app shows each change. Shuffle and Repeat toggle in the app too, and their LEDs follow.
- [ ] **Spotify elsewhere:** switch playback to the phone's own speaker. The Deck doesn't treat that as playing here.
- [ ] **Eject → Radio:** Spotify pauses, and the first Station plays. Its logo shows, and after a few seconds the stream title appears on the TFT's second line and in the LCD text, for stations that send one.
- [ ] **Radio buttons:** Next, Previous and Shuffle tune Stations, and Pause and Play work. The Station List opens with Repeat, and Play tunes the highlighted Station.
- [ ] **Eject → Spotify and back to Radio:** Spotify resumes where it was, and Radio plays again. Radio is reloaded on every switch back to it, so expect a second or so of buffering.
- [ ] **A long mute:** stay on Spotify for 10+ minutes, then Eject to Radio. It plays, not silence. That's the Phase 4 problem the reload fixes.
- [ ] **Engine restarts:** kill and restart each Engine's tmux session (11.3) while the controller runs. The console reports the lost connection and then `connected` again, and playback works again afterwards.

### 11.5 Edit the files: the Phase 8 exit criterion

For each change, edit with `sudo nano /etc/winampdeck/config.json` (or `stations.csv`), then Ctrl+C the controller and start it again.

- [ ] `"tft_brightness": 30`: the TFT is visibly dimmer, and the startup line says `30%`.
- [ ] `"lcd_scroll_ms": 150`: long LCD lines scroll twice as fast.
- [ ] A typo, such as `"tft_brightnes": 30`: the controller refuses to start, with `unknown setting "tft_brightnes"`. The panel stays untouched.
- [ ] An out-of-range value, such as `"tft_brightness": 150`: it refuses with `must be from 0 to 100, not 150`.
- [ ] `stations.csv`: move a Station to the top, or comment one out with `#`. After restarting, the Station List and Eject → Radio follow the change.
- [ ] Rename `config.json` away: the controller starts with the defaults (100%, 300ms). Put it back afterwards.

### 11.6 Safe Shutdown

This really powers the Pi off. Only do it when you're ready to power-cycle it.

- [ ] Hold Eject for 2 seconds. `Shutting down` shows on the LCD at the 2-second mark. The console prints `Safe Shutdown: systemctl poweroff`, and shortly afterwards the TFT and LCD go dark as systemd stops the controller. The Pi powers off: its green LED stops flashing. Then it's safe to remove power.

### 11.7 Results

**11.1, build (2026-10-03).** The build on the Pi had been killed for lack of memory the day before. The PC now cross-builds and deploys with `tools/deploy-pi.sh`: 184 unit tests pass in the container, and the deployed `winampdeck` starts on the Pi and loads the Pi's own `libpigpio.so.1`. Tested version: `a4662e3`.

**11.4, the real controller (2026-10-03).** Run from `~/winampdeck-deploy` with both Engines in tmux.
- Startup, auto-switch to Spotify from a phone, the Spotify buttons, Eject to Radio and back, the Radio buttons and the Station List all worked.
- **One bug found and fixed: Shuffle did nothing when the playlist already had shuffle on.** go-librespot sends `shuffle_context` and `repeat_context` only when a mode changes, so a session that starts with shuffle on brought no event. The controller believed shuffle was off, and each press asked for "on" again. The client now asks `/status` for both modes after every `active` and `metadata` event. Retested: the LEDs show the phone's state, and both buttons toggle from it.
- **A long mute:** after more than 10 minutes on Spotify, Eject to Radio played the same Station again, with its stream title. It's the live stream, because the Station is loaded afresh on every switch back.
- **Engine restart:** with an Engine's tmux session killed and started again, the controller reported the lost connection, reconnected, and playback worked again.

**11.5, editing the files (2026-10-03): the exit criterion.** All as listed:
- `tft_brightness: 30` dimmed the TFT.
- `lcd_scroll_ms: 150` doubled the scroll speed.
- A misspelt key and an out-of-range value each stopped the controller at startup, naming the setting.
- An edited `stations.csv` changed the Station order after a restart.

**11.6, Safe Shutdown (2026-10-03).** Holding Eject shut the Pi down.

**Deploying:**
- A running binary can't be overwritten by `scp`. The deploy script now uploads beside it and renames over it.
- The name `WinampDeck` resolved unreliably from the PC. The router listed two addresses for it: `192.168.0.249`, the Ethernet one, and `192.168.0.108`, probably left over from Wi-Fi. `tools/deploy-pi.sh pi@192.168.0.249` works around it.

## Phase 10 — packaging

**Goal** ([delivery plan](delivery-plan.md#phase-10--packaging)): a cold power-on reaches a working Deck every time, with no SSH session. Three systemd units do it ([systemd/](../systemd/)):

| Unit | Runs | As |
|---|---|---|
| `winampdeck-librespot.service` | go-librespot, from `/home/pi/go-librespot` with its `config.yml` there | `pi` |
| `winampdeck-mpv.service` | mpv, idle, with its socket at `/run/winampdeck-mpv/socket` | `pi` |
| `winampdeck.service` | the controller, `/usr/local/bin/winampdeck` | root |

- Both Engines run as `pi`, because the shared `dmixer` device is only shared between processes of one user ([ADR 0004](adr/0004-audio-device-sharing.md)).
- The Engines restart whenever they exit. The controller restarts on failure, but gives up after 5 failures in a minute, so a mistake in `config.json` doesn't loop forever.
- The controller is ordered after the Engines without requiring them. At shutdown it therefore stops first, and switches the panel off.

### 12.1 Deploy and install

On the PC:

```bash
tools/deploy-pi.sh
```

On the Pi, stop anything started by hand, then install:

```bash
tmux kill-session -t librespot 2>/dev/null; tmux kill-session -t mpv 2>/dev/null
sudo ~/winampdeck-deploy/install.sh
```

`install.sh` puts the binaries in `/usr/local/bin` and the units in `/etc/systemd/system`, enables them, and copies `config.json`, `stations.csv` and `logos/` into `/etc/winampdeck` only where they're missing. It starts the Engines and restarts the controller. It ends with each unit's state:

- [ ] All three show `active (running)`.
- [ ] The panel comes up: `WINAMP` placeholder on the TFT.

Run the same two steps, deploy and `install.sh`, for every later update. An Engine is only restarted if its unit file changed, so an update doesn't interrupt Radio for longer than the controller's restart.

### 12.2 It works as a service

- [ ] Play from the phone, use the buttons, Eject to Radio and back: all as in [11.4](#114-run-the-controller).
- [ ] The logs are in the journal:
  ```bash
  journalctl -u winampdeck -u winampdeck-librespot -u winampdeck-mpv -f
  ```
  The controller's lines are the ones it printed to the console before: the startup line, `go-librespot: connected`, `mpv: connected to /run/winampdeck-mpv/socket`.

### 12.3 Reboot and cold power-on: the Phase 10 exit criterion

- [ ] `sudo reboot`: without logging in, the panel comes up by itself and Spotify and Radio both work. Note roughly how long it takes from power-on to the `WINAMP` screen.
- [ ] Safe Shutdown (hold Eject 2s), wait for the green LED to stop, unplug, plug in again: the same.
- [ ] Repeat the cold power-on a few times. It has to work every time.
- [ ] Pull the power without a Safe Shutdown, once, and plug it in again: it still comes up.

### 12.4 Failures recover

- [ ] Kill an Engine. systemd restarts it, and the controller reconnects:
  ```bash
  sudo systemctl kill -s KILL winampdeck-mpv
  journalctl -u winampdeck -n 5 --no-pager    # lost /run/winampdeck-mpv/socket ... then connected
  ```
  Then the same for `winampdeck-librespot`.
- [ ] Kill the controller (`sudo systemctl kill -s KILL winampdeck`): it's back within a few seconds, and Radio never stopped.
- [ ] Put a typo in `/etc/winampdeck/config.json` and `sudo systemctl restart winampdeck`. The panel stays dark, and after a few tries `systemctl status winampdeck` shows `failed`. `journalctl -u winampdeck -n 20 --no-pager` names the setting. Fix the file and restart the unit again.

### 12.5 Day to day

- **After editing `config.json` or `stations.csv`:** `sudo systemctl restart winampdeck`.
- **Logs:** `journalctl -u winampdeck -f`, or `-b` for everything since boot.
- **Running the controller by hand**, for its console output: `sudo systemctl stop winampdeck`, then `sudo winampdeck --mpv-socket /run/winampdeck-mpv/socket`. Start the unit again afterwards.
- **The panel test** needs the GPIO to itself too: `sudo systemctl stop winampdeck`, then `sudo winampdeck-panel-test ...`.
- **Turning it all off:** `sudo systemctl disable --now winampdeck winampdeck-librespot winampdeck-mpv`.
- **Updating go-librespot**, e.g. when phones see WinampDeck but can't connect: see [Updating go-librespot](#updating-go-librespot).

### 12.6 Results

**12.1, install (2026-10-03).** Version `7f8206a`. `install.sh` ran cleanly, and all three units were `active (running)` and enabled. It left the edited `/etc/winampdeck/config.json` alone: the controller's startup line showed the 400ms scroll step set there.

The journal showed the start order working as designed. All three units started in the same second, so the controller was up before either Engine was ready. It logged one `can't connect` line for each, retried, and connected to both:

```
WinampDeck controller 0.1.0: 60 Stations, TFT brightness 100%, LCD scroll step 400ms
mpv: can't connect to /run/winampdeck-mpv/socket (No such file or directory), retrying every 1s
go-librespot: can't connect (Connection refused), retrying every 2s
go-librespot: connected
mpv: connected to /run/winampdeck-mpv/socket
```

**12.3, reboot and cold power-on: the exit criterion.** After `sudo reboot`, and after a cold power-on, the Deck came up working by itself, with no SSH session. How long it takes from power-on to the `WINAMP` screen wasn't measured.

**Not run:** the failure checks in 12.4 (a killed Engine, a killed controller, a typo in `config.json` under systemd), and pulling the power without a Safe Shutdown. The reconnects and the config errors themselves were checked in [Phase 8](#117-results), with the controller run by hand.

## Phase 11 — Last Station

**Goal** ([delivery plan](delivery-plan.md#phase-11--last-station-), [ADR 0007](adr/0007-last-station-state-file.md)): after a power-on, the first switch to Internet Radio tunes the Station that was tuned at the last Safe Shutdown. The controller keeps it in `/var/lib/winampdeck/state.json`, as a position in `stations.csv` counted from zero: `{"station":12}`. systemd creates the directory for the controller's unit (`StateDirectory=`); `install.sh` and `deploy-pi.sh` never touch it.

### 13.1 Deploy and install

As in [12.1](#121-deploy-and-install): `tools/deploy-pi.sh` on the PC, `sudo ~/winampdeck-deploy/install.sh` on the Pi. The controller's unit changed, so `install.sh` reinstalls it.

- [ ] `ls -ld /var/lib/winampdeck` shows the directory, owned by root. There's no `state.json` in it yet.

### 13.2 The exit criterion

- [ ] Eject twice: Radio tunes the first Station, as before (nothing is remembered yet).
- [ ] Step to another Station, say the fifth. Hold Eject for a Safe Shutdown. "Shutting down" appears at the 2-second mark, as before.
- [ ] Power-cycle. The Deck starts in Stopped. Eject goes to Spotify, the second Eject to Radio, which plays the fifth Station.
- [ ] `cat /var/lib/winampdeck/state.json` shows `{"station":4}`, and `journalctl -u winampdeck -b -1 | grep "Last Station"` the `saved Station 4` line from before the shutdown.
- [ ] Tune another Station, then pull the plug without a Safe Shutdown. After power-on, Radio plays the fifth Station again.

### 13.3 Fallbacks

- [ ] `sudo rm /var/lib/winampdeck/state.json`, `sudo systemctl restart winampdeck`: Radio tunes the first Station.
- [ ] `echo garbage | sudo tee /var/lib/winampdeck/state.json`, restart: the Deck starts, Radio tunes the first Station, and the journal says why (`Last Station: ... isn't valid JSON`).
- [ ] With Spotify the Source and no switch to Radio since power-on, a Safe Shutdown leaves `state.json` as it was.

### 13.4 Results

**13.1, install (2026-10-16).** Version `ff4cbbd`. systemd created the directory for the controller's unit:

```
drwxr-xr-x 2 root root 4096 Oct 16 17:15 /var/lib/winampdeck
```

**13.2, the exit criterion.** A Station was tuned and the Deck shut down by holding Eject. After it booted, Radio played that Station. A second round, with another Station, came back with that one too. The contents of `state.json`, the journal's `saved Station` line, and the pull-the-plug check weren't recorded.

**13.3, fallbacks.** All three passed: a deleted `state.json` and a damaged one both gave the first Station, and a Spotify-only session left the file as it was.

## Phase 12 — Real spectrum analyzer

**Goal of Step 1** ([delivery plan](delivery-plan.md#phase-12--real-spectrum-analyzer-), research in `.tracker/spectrum-analyzer/research/audio-tap.md`): a copy of everything the Engines play, on a loopback sound card the controller can record from, without disturbing the sound. Each Engine plays to a new device, `deck`, which sends the audio both to the existing `dmixer` on the HAT and to a second mixer, `dmixloop`, on the kernel's loopback card (`snd-aloop`). The loopback takes its timing from the HAT (`timer_source`), so there's only one clock. No controller code is involved.

**Status (2026-10-17): done.** Step 1, the tap, passed all three checks: the soak, two hours on each Engine, and a recording that sounds like the music. Step 2, the analyzer in the controller, is built and checked on the Deck ([14.9](#149-the-analyzer-on-the-deck)); long play with it running is part of the Phase 9 soak. **The Pi is left on the experimental setup**: both Engines play to `deck`.

### 14.1 What the Pi had

Read with Radio playing, before any change:

- Kernel `6.18.50+rpt-rpi-v8`; `snd-aloop` is there, with the `timer_source` option.
- `dmixer` runs the HAT at `S16_LE`, 48000 Hz, stereo, `period_size 6000`, `buffer_size 18000` (its defaults). The loopback's mixer must match these exactly; they're pinned in `dmixloop` below, and `dmixer` itself is unchanged.
- Cards 0 (HAT) and 1 (HDMI) are taken, so the loopback is card 2.

### 14.2 The loopback

```bash
sudo cp /etc/asound.conf /etc/asound.conf.before-phase12
echo snd-aloop | sudo tee /etc/modules-load.d/snd-aloop.conf
echo "options snd-aloop index=2 pcm_substreams=1 timer_source=sndrpihifiberry.0.0" | sudo tee /etc/modprobe.d/snd-aloop.conf
```

Added to the end of `/etc/asound.conf` (the existing lines stay as they are):

```
# Phase 12 experiment: everything played to "deck" goes to the HAT and,
# as a copy, to the loopback, where the controller can record it.
pcm.dmixloop {
    type dmix
    ipc_key 1025
    ipc_key_add_uid false
    slave {
        pcm "hw:Loopback,0,0"
        format S16_LE
        channels 2
        rate 48000
        period_size 6000
        buffer_size 18000
    }
}

pcm.deckmulti {
    type multi
    slaves.a { pcm "dmixer" channels 2 }
    slaves.b { pcm "dmixloop" channels 2 }
    bindings.0 { slave a channel 0 }
    bindings.1 { slave a channel 1 }
    bindings.2 { slave b channel 0 }
    bindings.3 { slave b channel 1 }
    master 0
}

pcm.deck {
    type route
    slave { pcm "deckmulti" channels 4 }
    ttable.0.0 1
    ttable.1.1 1
    ttable.0.2 1
    ttable.1.3 1
}
```

After a reboot, `cat /proc/asound/cards` lists `2 [Loopback ]` and `/sys/module/snd_aloop/parameters/timer_source` starts with `sndrpihifiberry.0.0`.

Testing it with a tone, while the Engines are still on `dmixer`:

```bash
arecord -D hw:Loopback,1,0 -f S16_LE -r 48000 -c 2 -d 14 /tmp/boot.wav & speaker-test -D plug:deck -c 2 -t sine -l 1; wait
```

### 14.3 The Engines on `deck`

mpv, through a drop-in, so the unit from the repo stays as it is:

```bash
sudo mkdir -p /etc/systemd/system/winampdeck-mpv.service.d
sudo tee /etc/systemd/system/winampdeck-mpv.service.d/phase12-tap.conf <<'EOF'
# Phase 12 experiment: play to "deck" (HAT + loopback copy) instead of dmixer.
[Service]
ExecStart=
ExecStart=/usr/bin/mpv --no-config --idle --no-video --ytdl=no --no-input-terminal --quiet --input-ipc-server=/run/winampdeck-mpv/socket --audio-device=alsa/plug:deck
EOF
sudo systemctl daemon-reload
sudo systemctl restart winampdeck-mpv
```

go-librespot, in its `config.yml`, keeping a backup:

```bash
sed -i.before-phase12 's/^audio_device: plug:dmixer$/audio_device: plug:deck/' ~/go-librespot/config.yml
sudo systemctl restart winampdeck-librespot
```

While an Engine plays, both `/proc/asound/sndrpihifiberry/pcm0p/sub0/status` (HAT) and `/proc/asound/Loopback/pcm0p/sub0/status` (loopback) show `state: RUNNING`, with the same `period_size 6000`. Read them by card name, not number: the HAT isn't always card 0 (see 14.6). A recording of what's playing:

```bash
arecord -D hw:Loopback,1,0 -f S16_LE -r 48000 -c 2 -d 20 /tmp/radio.wav
```

### 14.4 The soak through the tap

`~/switch-soak-tap.sh` is the [Phase 4 soak](#72-the-switching-soak-script) adapted to this setup: mpv's socket is `/run/winampdeck-mpv/socket`, and after every switch both the HAT and the loopback must be `RUNNING` (counted as `device-not-running`). It finds the two cards by name, `/proc/asound/sndrpihifiberry` and `/proc/asound/Loopback`. It drives the Engines directly, so the controller is stopped first (`sudo systemctl stop winampdeck`), Spotify is started from the phone, and a Station is loaded with `aid auto` then `loadfile` over the socket, as in [7.1](#71-start-both-engines-with-log-files).

```bash
~/switch-soak-tap.sh 10 5 && ~/switch-soak-tap.sh 30 1 && ~/switch-soak-tap.sh 50 0.3
journalctl -u winampdeck-mpv -u winampdeck-librespot --since "-30min" | grep -iE "busy|xrun|underrun|underflow"
sudo systemctl start winampdeck
```

### 14.5 Undoing it

To go back to the setup from before Phase 12:

```bash
sudo rm -r /etc/systemd/system/winampdeck-mpv.service.d /etc/modules-load.d/snd-aloop.conf /etc/modprobe.d/snd-aloop.conf
mv ~/go-librespot/config.yml.before-phase12 ~/go-librespot/config.yml
sudo cp /etc/asound.conf.before-phase12 /etc/asound.conf
sudo systemctl daemon-reload && sudo systemctl restart winampdeck-mpv winampdeck-librespot
```

The loopback module stays loaded until the next reboot.

### 14.6 Results so far (2026-10-16)

**Check 3, a recording sounds like the music: passed.** Recordings of Radio and of Spotify from the loopback sounded exactly like what was playing, and the Engines' journals showed no errors. A test tone recorded at the same level it was played: peak 26226 of 32767 (−1.9 dBFS), so nothing in the copy attenuates it.

**The loopback across a reboot: passed.** With the module loaded from `/etc/modules-load.d`, it came up as card 2 with `timer_source=sndrpihifiberry.0.0`, and a tone recorded through it in full.

**Check 1, the Phase 4 soak through the tap: passed.** 90 switches (10×5s, 30×1s, 50×0.3s): 0 failed commands, the HAT and the loopback both `RUNNING` after all 180 recorded states, nothing in the kernel log, `throttled=0x0`, and the switching was audibly smooth. In the journal around it:
- Two mpv `Audio device underrun detected`, both while the Station was being loaded before the soak, none during it. The first came when `aid auto` brought back a Station muted long enough for its server to drop the connection (`Stream ends prematurely`, the long-mute behaviour in [ADR 0004](adr/0004-audio-device-sharing.md)); the second as the new stream started. Both are mpv short of network input, not the device. Check 2 will show whether any appear in steady play.
- go-librespot `429: Too many requests` during the 0.3s run: Spotify's servers throttling the stream of play/pause state reports. Not audio.

**Found along the way:**
- **When nothing plays to `deck`, the loopback stops.** It takes its timing from the HAT's stream through `deck`, so with no Engine playing, a recording gets no more data and `arecord` fails with `Input/output error` once its read times out. The controller's recorder in Step 2 must treat a read error or timeout as silence and reopen the device, not give up.
- **The HAT isn't always card 0.** On the boot of 2026-10-17 the kernel numbered HDMI as card 0 and the HAT as card 1 (the loopback stayed card 2, as set by `index=2`). Everything that plays refers to the HAT by name, `sndrpihifiberry` in `asound.conf` and in `timer_source`, so the Deck was unaffected; only status checks reading `/proc/asound/card0` were misled, and they now use the card names.
- On the Pi, the original `~/switch-soak.sh` is an older version than the one in [7.2](#72-the-switching-soak-script), without the `device-not-running` count; the tap copy has it.

**Check 2, Radio half (2026-10-17): passed.** Radio played from 09:19:54 to 11:37 (2h17m) after a cold power-on, with the controller running. mpv opened the audio device once, at the start, and logged nothing but Station titles after it; no underrun, xrun or busy message from either Engine, nothing about the loopback or I²S in the kernel log, `throttled=0x0`, both cards `RUNNING` at the end, and smooth by ear throughout. The Pi has no battery-backed clock, so units started at boot carry the time saved at the last shutdown until network time corrects it (here at 09:19:47); read the journal with `-b` rather than `--since` across a boot.

**Check 2, Spotify half (2026-10-17): passed.** Spotify played from 12:52 to 15:02 (2h10m) after another cold power-on, with the controller running, smooth by ear throughout. No underrun, xrun or busy message from go-librespot, `throttled=0x0`, both cards `RUNNING` at the end. Two things in the logs, neither about the audio:
- **Around 13:07 commands arrived 10–20 seconds late**, from the phone and from the buttons alike, then all at once, while the music played on undisturbed. go-librespot logged `failed put state ... context deadline exceeded` at 13:07:30 and 13:07:50: its state reports to Spotify's servers each hung for their full timeout, and commands waited behind them. A network hiccup between the Pi and Spotify, the same family as the `429` during the soak. It didn't recur.
- One `bcm2835-i2s ... FIFO clear timed out: no PCM clock` at 13:08:09, when a pause closed the HAT: the known harmless warning from [ADR 0004](adr/0004-audio-device-sharing.md).

To repeat check 2, the log commands for a run are:

```bash
journalctl -b -u winampdeck-mpv -u winampdeck-librespot | grep -iE "xrun|underrun|underflow|busy"
journalctl -b -k | grep -iE "aloop|xrun|i2s"
```

**Step 1 has passed: all three checks hold.** The setup in 14.2 and 14.3 is now the Deck's real one.

### 14.7 The tap's setup in the repo

Since Step 2 the setup is in the repo, and `install.sh` installs it:

| File in the repo | On the Pi | `install.sh` |
|---|---|---|
| [audio/asound.conf](../audio/asound.conf) | `/etc/asound.conf` | installs it only if there's none; warns if the one there has no `deck` |
| [audio/modules-load.d/snd-aloop.conf](../audio/modules-load.d/snd-aloop.conf), [audio/modprobe.d/snd-aloop.conf](../audio/modprobe.d/snd-aloop.conf) | `/etc/modules-load.d/`, `/etc/modprobe.d/` | always installs them, and loads the module |
| [systemd/winampdeck-mpv.service](../systemd/winampdeck-mpv.service) | `/etc/systemd/system/` | plays to `plug:deck` itself; the experiment's drop-in is removed |
| go-librespot's `audio_device: plug:deck` | `/home/pi/go-librespot/config.yml` | yours, as before; warns if it isn't `plug:deck` |

On this Pi, the first `install.sh` after Step 2 should change nothing audible: it reinstalls the same module files, keeps `/etc/asound.conf`, and restarts mpv on the same device without the drop-in. **Checked (2026-10-17):** no warnings, mpv runs from the unit alone, and Radio reaches the loopback (a 3-second recording peaked at 24371).

### 14.8 The cost of the analyzer's arithmetic

`winampdeck-spectrum-bench` times `SpectrumBands::levels`, the transform and band sums for one 2048-frame block, on noise. It's built with the other binaries (`build-pi/`, after a cross-build) and runs as `pi`, from the home directory (`/tmp` doesn't allow running programs):

```bash
~/winampdeck-spectrum-bench 2000
```

**Result (2026-10-17), Pi 3 at 1.2 GHz, controller running:** 140 µs per block, the same in three runs; at 20 blocks a second, 0.28% of one core. The research's estimate, from another ARM chip, was 50–150 µs.

### 14.9 The analyzer on the Deck

The controller records `hw:Loopback,1,0` and logs `Spectrum: listening to hw:Loopback,1,0` once it does. Deploy and `install.sh` as usual; nothing else to set up.

**How the loopback delivers audio (measured before building the recorder).** Whatever period the recorder asks for, it gets the HAT's: 6000 frames, arriving exactly every 125 ms. Measured with silence played to `deck` (inaudible, but it gives the loopback its timing) and `arecord --period-size=1200 -v`, timing each chunk read. So the recorder analyses each 125 ms chunk four times and releases the results over the next 125 ms, rather than updating the bars 8 times a second.

**Results (2026-10-17):**
- **The bars follow the music**, on Radio and on Spotify: bass on the left, the middle and right bars with the rest. They move smoothly, and no lag behind the music was noticed.
- **Pause and Source switches**: the bars fall to nothing and come back with the music.
- **mpv restarted** (`sudo systemctl restart winampdeck-mpv`) while Radio played: the bars fell, and followed the music again once the controller had reconnected (2 s) and the Station was back. The recorder logged nothing; it didn't need to reopen.
- **The loopback unavailable**: with its recording end held by an `arecord -N` started while the controller was stopped, the controller started normally, Radio played, the bars stayed flat, and the log had exactly one line in a minute of retries every 2 s: `Spectrum: can't open hw:Loopback,1,0: Device or resource busy; the bars stay flat, retrying`. One second after the `arecord` was stopped: `Spectrum: listening to hw:Loopback,1,0`, and the bars moved again with nothing restarted.
- **CPU**, per thread over 30 s of Radio: the recorder 0.9% of one core, the event loop (including drawing the TFT at 20 frames a second) 3.6%, pigpio's own thread 5.7%; the controller 10.2% in all, load average 0.26, `throttled=0x0`.

**Not yet run:** long play with the analyzer running, to show the audio stays as clean as in Step 1's checks. It's part of the Phase 9 soak.

---

## Updating go-librespot

go-librespot isn't installed by `install.sh` or `deploy-pi.sh`: it's the release binary in `/home/pi/go-librespot`, put there by hand in [5.1](#51-install-go-librespot---done-2026-09-23). It has to be updated by hand too, and sometimes it must be: Spotify changes its login and Connect protocol without notice, and older go-librespot versions then stop working until a release catches up ([ADR 0001](adr/0001-use-go-librespot-for-spotify-connect.md)).

### When to update

The typical symptom: the Spotify app lists WinampDeck and offers to connect, but after a few seconds it shows it as not connected again. Look at the Engine's log while connecting from the phone:

```bash
journalctl -u winampdeck-librespot -f
```

A login that Spotify refuses looks like this. The first step (`authenticated AP`) succeeds, the next one fails:

```
level=info msg="authenticated AP" username="..."
level=error msg="failed creating new session from iPhone" error="failed authenticating with login5: ... INVALID_CREDENTIALS"
level=info msg="refused zeroconf from iPhone"
```

Before updating, rule out the simpler causes: `timedatectl` should say `System clock synchronized: yes` (the Pi 3B has no clock of its own, and TLS fails with a wrong time), and `pgrep -a go-librespot` should list exactly one process. Then search the [go-librespot issues](https://github.com/devgianlu/go-librespot/issues) for the error and check the [releases](https://github.com/devgianlu/go-librespot/releases) for a fix.

### Update

The running version is the first line go-librespot logs:

```bash
journalctl -u winampdeck-librespot -b --no-pager | grep "running go-librespot"
```

Download the new release beside the old one, keep the old binary, and swap it in. Replace `v0.10.8` with the release you want; `latest` works too, but naming the version records what you installed:

```bash
VER=v0.10.8
mkdir -p /tmp/glr && cd /tmp/glr && rm -rf ./*
curl -fsSLO https://github.com/devgianlu/go-librespot/releases/download/$VER/go-librespot_linux_arm64.tar.gz
tar xzf go-librespot_linux_arm64.tar.gz
file go-librespot                                 # must say: ELF 64-bit LSB executable, ARM aarch64

cd ~/go-librespot
cp go-librespot go-librespot-previous.bak         # the version that's running now
cp state.json state.json.bak
sudo systemctl stop winampdeck-librespot
install -m 755 /tmp/glr/go-librespot ~/go-librespot/go-librespot
sudo systemctl start winampdeck-librespot
journalctl -u winampdeck-librespot -f
```

The asset is `go-librespot_linux_arm64.tar.gz` for the Pi's 64-bit Raspberry Pi OS, not the `armv6` ones. Stop the unit before replacing the binary: a running executable can't be overwritten in place. The controller notices go-librespot is gone, keeps Radio playing, and reconnects when it's back (`go-librespot: connected` in `journalctl -u winampdeck`).

### Check

- [ ] The log starts with `running go-librespot <new version>`, then `api server listening on 127.0.0.1:3678` and `zeroconf server listening`.
- [ ] Connect from a phone: `authenticated Login5`, then `accepted zeroconf from <phone>`.
- [ ] Play, Pause, Next and Eject to Radio and back work from the panel, and the TFT shows the cover. The controller only uses go-librespot's local API ([`LibrespotRest`](../src/adapters/librespot_rest.hpp), [`LibrespotEventStream`](../src/adapters/librespot_event_stream.hpp)); read the release notes for changes to it before jumping a minor version (`0.10` → `0.11`).
- [ ] Check `config.yml` against the new version's README if the log warns about unknown or renamed settings.

### If it still won't log in

The stored credentials in `state.json` may have been invalidated by the same Spotify change. Some versions then exit at startup with `INVALID_CREDENTIALS`, and systemd restarts them every few seconds, so the Deck never stays visible to phones. Remove the stored login and connect again from the phone:

```bash
sudo systemctl stop winampdeck-librespot
rm ~/go-librespot/state.json
sudo systemctl start winampdeck-librespot
```

### Roll back

```bash
sudo systemctl stop winampdeck-librespot
install -m 755 ~/go-librespot/go-librespot-previous.bak ~/go-librespot/go-librespot
cp ~/go-librespot/state.json.bak ~/go-librespot/state.json
sudo systemctl start winampdeck-librespot
```

### History

| Date | Version | Why |
|---|---|---|
| 2026-09-23 | 0.10.0 | First install ([5.1](#51-install-go-librespot---done-2026-09-23)). |
| 2026-12-19 | 0.10.8 | From 2026-12-07 Spotify refused every Connect login from 0.10.0 with login5 `INVALID_CREDENTIALS` ([go-librespot#458](https://github.com/devgianlu/go-librespot/issues/458)). Fixed upstream by [#461](https://github.com/devgianlu/go-librespot/pull/461), released in 0.10.8. After the update the iPhone connected at once; the stored credentials didn't need removing, and the controller worked unchanged. |

## What's next

The real controller runs the panel and both Engines (Phase 8), systemd starts all three on boot (Phase 10), Radio comes back on the Last Station (Phase 11), and the spectrum shows the music actually playing (Phase 12). Next:

- [Phase 9](delivery-plan.md#phase-9--full-integration-on-the-assembled-panel), last: the multi-day soak on the assembled panel. It should include the checks Phase 10 left out ([12.4](#124-failures-recover) and a power cut without a Safe Shutdown), Phase 11's pull-the-plug check, and Phase 12's: the audio as clean as before over long play with the analyzer running.
- Still open: Wi-Fi reliability with the HAT fitted. The Pi runs on Ethernet with Wi-Fi off until that's looked into. How long a muted stream survives no longer matters, because Radio is loaded afresh on every switch back to it.
