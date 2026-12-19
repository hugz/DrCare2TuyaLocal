# DrCare2TuyaLocal

**English** · [Français](README.fr.md)

Integrate the **Dr.Care DC SMB004 L** baby monitor camera (recognised as *SBM004 L*, a white-label Tuya device)
into **Home Assistant**: live video, PTZ, lullabies, temperature, humidity, alerts and microSD card.

| What | How | Needs Internet? |
|---|---|---|
| Video | camera → Tuya cloud → [go2rtc](https://github.com/AlexxIT/go2rtc) → Home Assistant | yes |
| Controls and sensors | Home Assistant ↔ camera, local Tuya protocol ([Tuya Local](https://github.com/make-all/tuya-local)) | no |
| Parent screen | direct link with the camera, unchanged | no |

The camera has **no RTSP and no ONVIF** (only ports 53 and 6668 are open): the only way to get the picture is
the Tuya cloud, which go2rtc can read.

## Contents

| Path | What it is |
|---|---|
| [`tuya_local/drcare_sbm004l_camera.yaml`](tuya_local/drcare_sbm004l_camera.yaml) | Tuya Local device profile (submitted to Tuya Local) |
| [`blueprints/script/tuya_ptz_step.yaml`](blueprints/script/tuya_ptz_step.yaml) | script blueprint: move the camera by one step |
| [section 6](#6-sensors-template-helpers) | template helpers to create in the UI: motion, too cold, too hot, microSD card size |
| [`dashboard/ptz-card.yaml`](dashboard/ptz-card.yaml) | PTZ cross for a dashboard |
| [`go2rtc/go2rtc.yaml`](go2rtc/go2rtc.yaml) | go2rtc stream example |

## 1. Tuya Smart app

go2rtc only accepts **Tuya Smart** accounts (not Smart Life, not the Dr.Care app). Reset the camera and add it
in the **Tuya Smart** app.

> [!CAUTION]
> Never remove the camera from the Tuya Smart app afterwards: it resets it, it gets a new *local key*
> (Tuya Local stops working) and leaves the account (go2rtc loses the video). Do not block its Internet access
> either: the video goes through the cloud.

## 2. Video with go2rtc

1. go2rtc **1.9.13 or later**. In its web UI: **Add → Tuya**, choose your region, enter the Tuya Smart email and
   password, **Login**. go2rtc lists one `tuya://…` line per camera.
2. This line contains your password: store it in an environment variable and reference it in `go2rtc.yaml`
   (see [`go2rtc/go2rtc.yaml`](go2rtc/go2rtc.yaml)).
3. Check `http://<go2rtc>:1984/stream.html?src=babyphone`: WebRTC is live, without delay.

## 3. Camera in Home Assistant

**Settings → Devices & services → Add integration → Generic Camera**:

| Field | Value |
|---|---|
| Stream source URL | `rtsp://<go2rtc>:8554/babyphone` |
| Still image URL | `http://<go2rtc>:1984/api/frame.jpeg?src=babyphone` |
| RTSP transport | TCP |
| Username / password | your go2rtc credentials, if any |

Home Assistant turns the RTSP stream back into WebRTC: the dashboard picture is live (VLC on the RTSP URL shows
about 2 s of delay, that is VLC's own buffer).

## 4. Controls with Tuya Local

1. Install **Tuya Local** by **@make-all** (HACS / Marketplace). Not *LocalTuya*, which is another project.
2. Until the profile is part of a Tuya Local release, copy
   [`tuya_local/drcare_sbm004l_camera.yaml`](tuya_local/drcare_sbm004l_camera.yaml) to
   `/config/custom_components/tuya_local/devices/` and restart Home Assistant.

   > [!WARNING]
   > A Tuya Local update replaces that folder: copy the file again after each update.
3. Add the integration with **SmartLife cloud-assisted setup**: in the Tuya Smart app, *Me → ⚙️ → Account and
   Security → User Code*, then scan the QR code. Device ID and local key are filled in for you; the protocol is
   **3.5**.
4. Choose the device type **Baby monitor camera** and name the device **Baby phone** (the files below use
   `baby_phone_*` entity IDs; if yours differ, for example with the room name in front, replace them).

To change the profile later, edit the file, copy it again and restart: there is no need to remove the device.

### Data points

| DP | Function | Values |
|---|---|---|
| 101 | status light | boolean |
| 103 / 104 / 105 | flip image / watermark / privacy mode | booleans |
| 106 | motion sensitivity | `"0"` low, `"1"` medium, `"2"` high |
| 108 | night vision | `"0"` auto, `"1"` off, `"2"` on |
| 109 | microSD capacity | text `total\|used\|free` in KB |
| 110 | microSD status | 1 normal, 2 fault, 3 full, 4 formatting, 5 missing |
| 111 / 117 | format microSD / format progress | button / 0 to 100 |
| 116 / 119 | PTZ stop / direction | write only; `"0"` up, `"1"` up-right, `"2"` right, `"4"` down, `"6"` left |
| 134 | motion detection | boolean |
| 142 / 143 | temperature / humidity | tenths of °C (stays °C when the app shows °F) / % |
| 150 / 151 | record to microSD / mode | boolean / `"1"` on event, `"2"` continuous |
| 160 | speaker volume | 1 to 10 |
| 188 | anti-flicker | `"0"` off, `"1"` 50 Hz, `"2"` 60 Hz |
| 212 | **all alerts** | base64 JSON; type in `cmd`: `ipc_motion`, `ipc_temp_low` (`ipc_temp_high` expected) |
| 234 / 235 | lullaby / track | `"1"` / `"0"`; `"0"` to `"7"` = tracks 1 to 8 |
| 240 | temperature unit | `"0"` °C, `"1"` °F |
| 241 / 242 | high / low temperature alert | booleans |
| 243 / 244 | high / low temperature limit | °C, 20-38 and 0-37 |

Not exposed: 127 (last alert type, same as 212), 168/169 (motion zone), 245/246 (limits in °F), 232, 239,
247-250 (unknown). Not supported by this camera: PTZ presets, siren, sound and cry detection, person and pet
detection, motion tracking, PTZ diagonals other than up-right. The two-way / one-way talk mode is an app setting,
not a DP.

## 5. PTZ step script (blueprint)

A direction command keeps the camera turning **until PTZ stop is sent** (a full turn otherwise). The blueprint
presses the direction, waits, then presses stop.

[![Import the blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhugz%2FDrCare2TuyaLocal%2Fblob%2Fmain%2Fblueprints%2Fscript%2Ftuya_ptz_step.yaml)

Create a script from it (for example `script.baby_phone_ptz_step`), pick the PTZ buttons, then call it:

```yaml
action: script.baby_phone_ptz_step
data:
  direction: left   # up, down, left, right
  duration: 0.5     # optional, seconds
```

## 6. Sensors (template helpers)

The *Alert* event entity keeps the time of the last alert and never goes back to a "clear" state. Six **template
helpers**, created in the UI, give usable sensors: **Settings → Devices & services → Helpers → Create helper →
Template**, then *Template a binary sensor* or *Template a sensor*. In each one, pick the **Baby phone** device
in *Device* to attach it to the camera.

Entity IDs assume the device is named **Baby phone** (see step 4): replace `baby_phone_` with your own prefix if
needed.

**Binary sensors**

| Name | Device class | State template |
|---|---|---|
| Motion | Motion | see below (1) |
| Too cold | Cold | see below (2) |
| Too hot | Heat | see below (3) |

(1) On for 1 to 2 minutes after a motion alert (the template is evaluated again every minute):

```jinja
{% set e = 'event.baby_phone_notification' %}
{% set m = state_attr(e, 'message') %}
{% set t = as_datetime(states(e), none) %}
{{ m is string and t is not none
   and (m | base64_decode | from_json).get('cmd') == 'ipc_motion'
   and now() - t < timedelta(minutes=1) }}
```

(2) Temperature below the low limit set in the camera, with the low alert enabled:

```jinja
{{ is_state('switch.baby_phone_low_temperature_alert', 'on')
   and states('sensor.baby_phone_temperature') | float(99)
     < states('number.baby_phone_low_temperature_limit') | float(-99) }}
```

(3) Temperature above the high limit, with the high alert enabled:

```jinja
{{ is_state('switch.baby_phone_high_temperature_alert', 'on')
   and states('sensor.baby_phone_temperature') | float(-99)
     > states('number.baby_phone_high_temperature_limit') | float(99) }}
```

**microSD sensors** (dp 109 is a text `total|used|free` in KB, exposed as the `memory_card_capacity`
attribute of the SD card status sensor)

| Name | State template | Device class | State class | Unit |
|---|---|---|---|---|
| SD card total | `{{ (state_attr('sensor.baby_phone_sd_card_status', 'memory_card_capacity').split('\|')[0] \| int(0) / 1048576) \| round(2) }}` | Data size | Measurement | GiB |
| SD card used | same with `[1]` | Data size | Measurement | GiB |
| SD card free | same with `[2]` | Data size | Measurement | GiB |

In *Advanced options → Availability* of each microSD sensor (unavailable without a card):

```jinja
{{ states('sensor.baby_phone_sd_card_status') in ['normal', 'full']
   and (state_attr('sensor.baby_phone_sd_card_status', 'memory_card_capacity') | string).split('|')[0]
       | int(0) > 0 }}
```

Motion detection and the temperature alerts must be enabled on the camera (switches of the Tuya Local device).

> [!NOTE]
> If the Tuya Local device is ever removed and added again, the helpers lose their link to it. Choosing the
> device again is not enough: clear the *Device* field, save, then select the device again and save.

## 7. Dashboard

[`dashboard/ptz-card.yaml`](dashboard/ptz-card.yaml): four arrows and a stop button, to put under a
*picture-glance* card of the camera with `camera_view: live`. Needs
[button-card](https://github.com/custom-cards/button-card). Tap an arrow for a short step, hold it for a long
one.

## Good to know

- The *local key* changes each time the camera is paired again: the Tuya Local device must then be set up again.
- Give the camera a fixed IP (DHCP reservation): Tuya Local reaches it by IP.
- The 8 lullabies are in the firmware; they cannot be replaced.
- microSD recordings can only be played back in the Tuya Smart app.

## License

[MIT](LICENSE)
