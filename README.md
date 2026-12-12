# Crisp Mic on PipeWire

This repository contains the accepted microphone setup for a laptop with an
internal mic and a shared analog audio jack used by Creative Pebble speakers
or wired JBL headphones.

The live chain uses PipeWire's stock WebRTC echo canceller:

```text
Internal mic -> capture.raw_mic -> libspa-aec-webrtc -> Crisp Mic
Apps -> Pebbles (microphone-echo-cancelling) -> analog jack
```

`Crisp Mic` is one mono virtual microphone. It keeps noise suppression on,
with gain control and transient suppression disabled. Its persistent output
gain is +2.5 dB. The Pebbles virtual sink provides the speaker reference used
for echo cancellation, while the physical output volume remains under the
user's control.

## Shared-jack modes

The analog jack reports both cables as the same headphone port, so it cannot
automatically tell Pebbles from JBL headphones. Use the selector after
swapping the cable:

```sh
crisp-wired-audio pebbles
crisp-wired-audio headphones
crisp-wired-audio status
```

Pebbles mode selects `pebble_out` and `mic_crisp`. Headphones mode selects the
physical analog output and the raw internal mic, avoiding echo cancellation
and noise suppression when the headphones provide no speaker bleed.

The selector changes defaults only. Existing application streams keep their
current routes, so an active call or capture is not interrupted; restart an
application if it needs to pick up the new default immediately.

Two desktop launchers are installed with the selector:

- **JBL Headphones (wired)**
- **Pebble Speakers (Crisp Mic)**

## Install

```sh
install -Dm755 scripts/crisp-wired-audio \
  ~/.local/bin/crisp-wired-audio
install -Dm644 config/crisp-jbl-headphones.desktop \
  ~/.local/share/applications/crisp-jbl-headphones.desktop
install -Dm644 config/crisp-pebble-speakers.desktop \
  ~/.local/share/applications/crisp-pebble-speakers.desktop
install -Dm644 config/90-crisp-mic.conf \
  ~/.config/pipewire/pipewire.conf.d/90-crisp-mic.conf
install -Dm644 config/wireplumber/80-mic-volume.conf \
  ~/.config/wireplumber/wireplumber.conf.d/80-mic-volume.conf
install -Dm644 config/crisp-volume.service \
  ~/.config/systemd/user/crisp-volume.service

systemctl --user daemon-reload
systemctl --user enable --now crisp-volume.service
update-desktop-database ~/.local/share/applications
```

The microphone graph itself is already running when these files are installed.
Changing the PipeWire configuration requires restarting the user's audio
session, so do that only when no call or capture is active.

## Useful checks

```sh
pactl get-default-sink
pactl get-default-source
pactl list short sinks
pactl list short sources
systemctl --user status crisp-volume.service
```

The old Buds reconnect, Bluetooth profile, EQ, and keep-alive automation is no
longer part of the live setup or this repository.

## Repository contents

- `config/90-crisp-mic.conf` — stock mono WebRTC graph
- `config/crisp-volume.service` — maintains the +2.5 dB virtual mic gain
- `config/wireplumber/80-mic-volume.conf` — persists the same gain
- `scripts/crisp-wired-audio` — manual shared-jack mode selector
- `config/crisp-*.desktop` — desktop launchers for the two modes

The older experimental source and measurement scripts remain in the tree for
reference; the current live configuration does not load the experimental
plugin.
