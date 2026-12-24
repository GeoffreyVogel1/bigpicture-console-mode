# bigpicture-console-mode

Turns a **KDE Plasma 6 (Wayland)** PC into a "console" when Steam Big Picture
launches: it automatically switches both **displays** and **audio** to the TV,
then restores everything when you exit.

Built for a multi-monitor + TV setup, with automatic priority given to a Bluetooth headset.

It also solves the well-known problem where **games launched from Big Picture land on the
wrong display on KDE Wayland**: by turning off the other displays while in Big Picture, the
only remaining output is the TV, so every game ends up there without any per-game rules.

> **Note:** this whole project — script, service, installer and docs — was built with the
> help of [Claude](https://claude.ai) (Anthropic), through an iterative debugging session
> on a real machine. Config values in the script are specific to that setup; see
> "Adapting to your hardware" below to make it yours.

## What it does

- **Big Picture launched** → the TV turns on (alone), the desktop displays turn off, sound moves to the TV. Games launched from Big Picture therefore all land on the TV.
- **Big Picture closed** → the desktop displays turn back on, the priority order (primary screen) is restored, the TV turns off, sound returns to the desktop output.
- **Bluetooth headset connected** → it takes audio priority, whether you're in Big Picture or on the desktop. Disconnected → sound falls back to the TV (in Big Picture) or the desktop output.
- **Anti-flicker in games**: a hysteresis prevents the displays from flickering when a game comes to the foreground and briefly hides Big Picture.

Everything runs as a **systemd user service**, started automatically on login.

## Dependencies

- `kscreen-doctor` (ships with KDE Plasma)
- `wpctl` and `pw-dump` (ship with PipeWire / WirePlumber)
- `jq`
- `kdotool` (Wayland window detection)

On CachyOS / Arch:

```bash
paru -S kdotool jq
```

(the rest ships with Plasma and PipeWire)

## Installation

```bash
git clone https://github.com/GeoffreyVogel1/bigpicture-console-mode.git
cd bigpicture-console-mode
./install.sh
```

The installer copies the script to `~/.local/bin/`, the service to
`~/.config/systemd/user/`, and enables the service.

Check it's running:

```bash
systemctl --user status bigpicture-screens.service
```

## ⚠️ Adapting to your hardware

The script contains **hardware-specific values** (display names, audio sinks).
They're grouped in the `CONFIGURATION` block at the top of `bigpicture-screens.sh`.
If you reinstall on the **same hardware**, nothing to change. Otherwise, update these values.

### Finding display names

```bash
kscreen-doctor -o
```

Spot the outputs (`HDMI-A-1`, `DP-2`, `DP-3`, `DP-4`...). Put the TV in `TV=`
and the desktop displays in `DESKTOP_SCREENS`. Set the desired order (the `:1` = primary
screen) in `SCREEN_PRIORITIES`.

### Finding audio sinks

```bash
pw-dump | jq -r '.[] | select(.info.props."media.class"=="Audio/Sink") | .info.props."node.name"'
```

- The **HDMI** output looks like `alsa_output.pci-0000_0c_00.1.hdmi-stereo`.
  ⚠️ The suffix (`hdmi-stereo`, `hdmi-stereo-extra2`...) changes depending on which displays
  are active, so we only keep the stable **prefix**: `alsa_output.pci-0000_0c_00.1.hdmi`.
  → put it in `AUDIO_TV_PREFIX`.
- The **desktop** output (interface / sound card) → put it in `AUDIO_DESKTOP_PREFIX`
  (a prefix is enough here too).

### Checking the Big Picture window title

Launch Big Picture, then:

```bash
kdotool search --class steam | while read id; do kdotool getwindowname "$id"; done
```

You should see `Steam Big Picture Mode`. If Steam changes this title one day, update it
in `BP_TITLE`.

After any change:

```bash
systemctl --user restart bigpicture-screens.service
```

## Optional: waking the TV via Home Assistant (no CEC)

Some GPUs/drivers never send a CEC power-on signal over HDMI, so the TV stays in
standby even though the display output is enabled. If you have the TV exposed as a
`media_player` entity in Home Assistant, the script can call it to wake the TV before
switching to Big Picture.

1. Create `~/.config/bigpicture-screens/secrets.conf` (outside this repo, never commit it):

   ```bash
   HA_URL="http://<home-assistant-host>:8123"
   HA_TOKEN="<a Home Assistant long-lived access token>"
   TV_ENTITY_ID="media_player.<your_tv_entity>"
   TV_SOURCE="<HDMI input the PC is wired to, e.g. HDMI1, or leave empty to skip>"
   ```

   - Get a token from Home Assistant: your profile (bottom left) → Security →
     Long-Lived Access Tokens.
   - Find the entity_id under Settings → Devices & Services → Entities.
   - Find the right HDMI input by checking which one shows as connected (e.g. a
     `sensor.<tv>_active_source`-style entity's `connected_inputs` attribute, if your
     integration exposes one) while only the PC is plugged in/powered.
2. `chmod 600 ~/.config/bigpicture-screens/secrets.conf`.
3. Restart the service: `systemctl --user restart bigpicture-screens.service`.

If `secrets.conf` doesn't exist, this step is skipped entirely and nothing changes.

⚠️ The wake-up call only fires when the TV's reported state is exactly `off`. This is
intentional: some Home Assistant TV integrations send a raw power-*toggle* key when they
can't otherwise confirm the current state (e.g. the state is `unavailable`/`unknown`), which
could turn an already-on TV **off** instead of waking it. As a result, a TV in deep
standby/fully unreachable won't be woken by this — only a TV correctly reporting `off`.

## Usage

Nothing to do day to day: launch Steam Big Picture as usual, everything switches on its own.
For a true "sit down and everything's on the TV" mode, you can create a shortcut that runs
`steam -bigpicture`.

## Troubleshooting

Watch the logs live:

```bash
journalctl --user -u bigpicture-screens.service -f
```

- **"sink not found for prefix ..."** → the audio prefix doesn't match any sink.
  Re-check `AUDIO_TV_PREFIX` / `AUDIO_DESKTOP_PREFIX` with the `pw-dump` command above.
- **Displays flicker in games** → increase `HYSTERESIS` (e.g. `6` = ~12s).
- **Already-playing sound doesn't switch** → expected: only streams started *after* the
  switch follow the default-output change. A game launched from Big Picture starts after,
  so it correctly plays on the TV.
- **Nothing happens when launching Big Picture** → check that `bp_visible` actually detects
  the window (the `kdotool` command in the "title" section above).
- **`applying config failed! ... I18N_EXCESS_ARGUMENTS_SUPPLIED`, or only some displays
  switch (e.g. one desktop screen comes back on, or the TV never turns on)** → some
  GPUs/drivers can only drive a limited number of **simultaneous active outputs** (e.g. 3).
  If `TV` + all of `DESKTOP_SCREENS` exceeds that limit, briefly enabling one before
  disabling another gets rejected outright. `go_bigpicture()`/`go_desktop()` already handle
  this by freeing a pipe (disabling one output) *before* enabling the next, so the live
  output count never exceeds 3 at once — if your GPU's limit is lower, you may need to
  adjust the order/grouping further.
- **A display name (`DP-x`) stops being found** (`Output with name or uuid DP-x not found`
  in the logs) → DisplayPort/HDMI connector numbering can shift after a reboot, cable
  change, or swapped monitor. Re-run `kscreen-doctor -o` (and `ddcutil detect` to match
  connector → physical monitor by EDID) and update `DESKTOP_SCREENS`/`SCREEN_PRIORITIES`/`TV`.

## Uninstall

```bash
./uninstall.sh
```

## How it works (technical summary)

A systemd user service runs a loop that, every 2 seconds:

1. checks whether the `Steam Big Picture Mode` window is visible (via `kdotool`);
2. switches displays (`kscreen-doctor`) + audio (`wpctl set-default`) based on state,
   enabling/disabling outputs one at a time in an order that never asks the GPU to drive
   more than 3 simultaneous active outputs (see Troubleshooting), then verifies the switch
   actually stuck via `kscreen-doctor -j` and retries next cycle if not;
3. applies a hysteresis to ignore brief disappearances of Big Picture;
4. monitors Bluetooth headset connect/disconnect to give it audio priority.

Audio sinks are resolved by **`node.name` prefix** (via `pw-dump | jq`) because the ID
and suffix change depending on which outputs are active.

## Background

On Windows, switching display + audio for Big Picture has been solved for years (AutoHotKey
scripts, tray apps, etc.). On Linux — especially KDE Plasma Wayland — there was no
equivalent all-in-one solution: existing tips only cover isolated pieces (forcing Big
Picture onto one screen via KWin rules, changing resolution per game, switching audio by
hand), and the "games launch on the wrong screen" problem was a recurring, unsolved
complaint.

This project combines everything into a single automatic service: window detection,
display switching, audio routing, Bluetooth priority and anti-flicker hysteresis — with no
per-game configuration.

Built with [Claude](https://claude.ai) (Anthropic).

## License

MIT — do whatever you want with it.
