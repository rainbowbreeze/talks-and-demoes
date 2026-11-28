# Home Assistant Intro Session (30 mins)
_Last update: 2026-11-28_


## Introduce myself
https://rainbowbreeeze.carrd.co/
<br />
<br />


## Audience check
Who is using Home Automation solutions, and what are you using?
<br />
<br />


## What offers the market
https://www.google.com/search?q=software+for+home+automation

Home Assistant is not the only option: there are also [OpenHAB, Domoticz, Hubitat, HomeSeer](https://www.youtube.com/watch?v=A4jrE_MtRWc), and other specialized solutions.
<br />
<br />


## Why Home Assistant?
Because Home Assistant:
- Follows the [Open Home Foundation vision](https://www.openhomefoundation.org/) and its three principles:
  - **Privacy**: control your personal data
  - **Choice**: mix and match devices (thousands of official and community [integrations](https://www.home-assistant.io/integrations/))
  - **Sustainability**: repurpose your hardware
- Has an official web client, Android & iOS companion apps, and exposes APIs for external integrations
- Is [worldwide adopted](https://analytics.home-assistant.io/) (check live stats — 361k+ active installations, 12k+ in Italy as of Sept 2024)
- Has [11+ years](https://www.home-assistant.io/blog/2023/09/17/10-years-home-assistant/) of active development
- Is one of the most active open-source projects in the world ([GitHub’s 2023 Octoverse report](https://github.blog/news-insights/research/the-state-of-open-source-and-ai/#the-state-of-open-source) — #2 worldwide)
- Backed by [Nabu Casa](https://www.nabucasa.com/) and a massive community of contributors

Introductory videos:
- [Intro video #1](https://www.youtube.com/watch?v=pVxoSXeC2Jw)
- [Intro video #2](https://www.youtube.com/watch?v=sVqyDtEjudk)
<br />
<br />


## Install Home Assistant
- Homepage of the project: https://www.home-assistant.io/
- Source code: https://github.com/home-assistant
- The many ways to install HA: https://www.home-assistant.io/installation/

### Main installation options
- **Home Assistant OS** (recommended for most users): all-in-one — flash, reboot, and connect.
  - Requires dedicated hardware (physical or virtualized); includes the built-in Add-on store.
  - Formerly called *HASSIO* (many older guides still use that name).
- **Home Assistant Container**: already using Docker? Run HA as a container.
  - You manage the OS and external companion tools yourself (Grafana, Node-RED, Eclipse Mosquitto, media folders, DuckDNS, etc.).
- **Home Assistant Supervised** & **Home Assistant Core**: for advanced users who want full control over the Linux/Python environment.
  - [Step-by-step Core install guide on an existing Raspberry Pi (IT)](https://indomus.it/guide/come-installare-e-configurare-home-assistant-su-un-raspberry-pi-gia-in-uso/)

### Hardware & quick ways to try it
- **Dedicated hardware by Nabu Casa**: [Home Assistant Green](https://www.home-assistant.io/green) (plug-and-play), [Home Assistant Yellow](https://www.home-assistant.io/yellow) (modular/configurable) _(and the earlier [Home Assistant Blue](https://www.home-assistant.io/blue))_.
- **VirtualBox**: quick way to try Home Assistant OS on Windows or macOS without dedicated hardware.
- **Raspberry Pi (HA OS deep dive)**: https://www.home-assistant.io/installation/raspberrypi
  - Flash with Balena Etcher or Raspberry Pi Imager
  - Guide: [How to Install Home Assistant OS on Raspberry Pi 4 over the Network](https://peyanski.com/home-assistant-os-on-raspberry-pi-4-over-the-network/)
<br />
<br />


## Onboarding
https://www.home-assistant.io/getting-started/onboarding/

At first login, create the administrator account (you can add more users later, e.g. with customized dashboards).

Show the different pieces of the UI:
- **Dashboards** (formerly *Lovelace*): https://www.home-assistant.io/dashboards/
  - Customizable per user and device resolution, made of **Cards** and **Views/Panels** (climate, security cameras, floorplan, wall tablet, etc.)
  - Configurable via UI or [YAML](https://www.home-assistant.io/dashboards/dashboards/)
  - Interactive [online demo](https://demo.home-assistant.io/) and [Lovelace UI overview (IT)](https://indomus.it/formazione/lovelace-ui-cose-e-come-funziona-il-frontend-home-assistant/)
- **Settings**
  - **Integrations**: https://www.home-assistant.io/integrations/
    - Container for code that tells HA how to work with a specific device or web service. From the dev docs: *"Each integration is responsible for a specific domain within Home Assistant. Integrations can listen for or trigger events, offer actions/services, and maintain states."*
  - **Devices and entities**: https://www.home-assistant.io/docs/glossary#entity
  - **Areas and Zones**: start modeling your "Smart Home"
  - **System Logs**: quick check for troubleshooting
- **Developer Tools**: toolset to test actions, inspect states, templates, and fire events
- **Energy**: built-in energy monitoring dashboard

Enable [Advanced mode](https://www.home-assistant.io/blog/2019/07/17/release-96/#advanced-mode) in the user profile to unlock additional options and components in the Add-on store.

- **Add-ons**: https://www.home-assistant.io/addons/
  - Install [File Editor](https://github.com/home-assistant/hassio-addons/tree/master/configurator) to edit configuration files directly from the UI
  - [Other essential add-ons to install (IT)](https://indomus.it/formazione/gli-imprescindibili-gli-add-on-essenziali-da-installare-su-hassio/)
- **HACS (Home Assistant Community Store)**: https://hacs.xyz — extra community integrations and dashboard cards
  - [Official installation guide](https://hacs.xyz/docs/use/download/download/) | [Italian guide (IT)](https://indomus.it/guide/installare-hacs-home-assistant-community-store-sul-proprio-hub/)
- **Companion app**: https://companion.home-assistant.io/
<br />
<br />


## Actions
Explain what an action is: https://www.home-assistant.io/docs/glossary#action

Use **Developer Tools → Actions** to test data passed in an action call.

Send a simple notification with a message: https://www.home-assistant.io/integrations/persistent_notification/
```yaml
action: notify.persistent_notification
data:
  message: Welcome to this wonderful event!
```

Send a notification with dynamic template information:
```yaml
action: notify.persistent_notification
data:
  message: "Next dawn will be at {{ states('sensor.sun_next_dawn') }}"
```

More details on action calls: https://www.home-assistant.io/docs/scripts/perform-actions/
<br />
<br />


## Create the first automation
https://www.home-assistant.io/docs/automation/

### Anatomy of an automation
https://www.home-assistant.io/docs/automation/basics/
- **[Triggers](https://www.home-assistant.io/docs/automation/trigger/)**: what starts the automation (Time, State, Event, Home Assistant, Webhook, Geolocation, Device, etc.)
  - [Time-based triggers guide (IT)](https://indomus.it/formazione/automazioni-su-base-temporale-in-varie-modalita-su-home-assistant/)
- **[Conditions](https://www.home-assistant.io/docs/automation/condition/)** *(optional)*: checks that must pass before actions run ([full list](https://www.home-assistant.io/docs/scripts/conditions/))
- **[Actions](https://www.home-assistant.io/docs/automation/action/)**: what the automation does

### Demo
- Automation editor: https://www.home-assistant.io/docs/automation/editor/
- Create a time-triggered alert close to the session end time using `persistent_notification`: https://www.home-assistant.io/integrations/persistent_notification/
- Tip: you can manually fire events for testing in **Developer Tools → Events** (e.g., `homeassistant_stop`).

### Organizing configuration files
- [How to split `configuration.yaml` (IT)](https://indomus.it/guide/configuration-yaml-come-suddividere-il-file-di-configurazione-di-home-assistant/)
- Video: [Understanding YAML as it's used in Home Assistant Config files](https://www.youtube.com/watch?v=FfjSA2o_0KA)
<br />
<br />


## Add entities and sensors

### Add the Workday integration
https://www.home-assistant.io/integrations/workday/

### Add a new WiFi Plug device
Add a TP-Link Tapo P155 smart plug: https://www.home-assistant.io/integrations/tplink
- [Reset](https://www.tp-link.com/no/support/faq/2612) the plug by pressing the power button for 10 seconds
- Provision using [python-kasa CLI](https://python-kasa.readthedocs.io/en/latest/cli.html#provisioning):
```bash
python3 -m venv venv
source venv/bin/activate
pip install python-kasa

kasa --host 192.168.0.1 wifi scan
kasa --host 192.168.0.1 wifi join Pocket-Rainbow
```

Keytype: `wpa2_psk`

Find the IP address of the plug ([nmap reference](https://www.redhat.com/sysadmin/quick-nmap-inventory)):
```bash
nmap -sn 192.168.134.0/24
```

### Add Android IP Cam integration
- https://www.home-assistant.io/integrations/android_ip_webcam/
- https://www.home-assistant.io/integrations/camera/
- Show the dashboard with the live camera stream
<br />
<br />


## Create the first script

Edit `configuration.yaml` using the **File Editor** add-on to allow access to the snapshot folder:
```yaml
homeassistant:
  allowlist_external_dirs:
    # used for camera screenshots
    - /config/www/cameras
```

Create the script (`/config/www/` on disk maps to `/local/` in notification URLs):
```yaml
alias: Camera snapshot
description: Send a screenshot of the camera
icon: mdi:camera
sequence:
  - action: camera.snapshot
    metadata: {}
    data:
      filename: /config/www/cameras/moca_snapshot.jpg
    target:
      device_id: YOUR_CAMERA_DEVICE_ID
  - action: notify.persistent_notification
    metadata: {}
    data:
      title: Camera snap
      message: "**Garage Motion** ![Garage Motion](/local/cameras/moca_snapshot.jpg)"
```
<br />
<br />


## Add a Bluetooth thermometer
Xiaomi Smart LCD Screen Digital Thermometer 2 (LYWSD03MMC)
- Flash / retrieve keys with https://atc1441.github.io/TelinkFlasher.html
  - Mi token: `YOUR_MI_TOKEN`
  - Mi bind key: `YOUR_MI_BIND_KEY`
- Show its cost: https://www.aliexpress.com/item/1005002401046796.html
- Show the new sensor in Integrations
<br />
<br />


## Accessing Home Assistant from anywhere

Easy way: subscribe to **Home Assistant Cloud** offered by Nabu Casa: https://www.nabucasa.com/
- Control your Home Assistant from anywhere, fully encrypted
- Free 31-day trial
- Privacy-first — you control what is exposed: https://www.nabucasa.com/privacy/
- Pricing: https://www.nabucasa.com/pricing/ _(6.50 USD/month or 65 USD/year, excluding VAT/sales tax — check link for latest pricing)_
- About Us: meet the team behind Home Assistant

### Voice assistant integration (Google Assistant / Nest)
- [Integrate Google Nest with Home Assistant via Nabu Casa Cloud (IT)](https://indomus.it/guide/integrare-google-home-assistant-con-home-assistant-via-cloud-a-pagamento/)
- [Integrate Google Nest with Home Assistant for free via GCP (IT)](https://indomus.it/guide/integrare-gratuitamente-google-home-assistant-con-home-assistant-via-gcp/)
<br />
<br />


## What you can attach & next steps
- Hardware & DIY:
  - [M5Stack Atom Lite ESP32](https://shop.m5stack.com/products/atom-lite-esp32-development-kit)
  - [M5 Atom Lite + Home Assistant + ESPHome + Capacitive Soil Sensor](https://www.emadashi.com/2021/01/m5-atom-lite-home-assistant-esphome-and-capacitive-soil-sensor/)
  - [Sonoff products](https://sonoff.tech/products/)
  - [Home Assistant NFC Tags](https://www.home-assistant.io/blog/2020/09/15/home-assistant-tags/)
- Power-user next steps:
  - [Using Visual Studio Code to edit HA configuration files (IT)](https://indomus.it/progetti/modificare-i-file-di-configurazione-home-assistant-core-su-raspbian-con-visual-studio-code-vscode/)
  - [Running Home Assistant on Proxmox (IT)](https://www.vincenzocaputo.com/home_assistant/home-assistant-addio-docker-benvenuto-proxmox-417)
<br />
<br />


## To remain updated

- The Home Assistant Blog: https://www.home-assistant.io/blog/
- The Home Assistant Community: https://community.home-assistant.io/
- [inDomus (IT)](https://indomus.it/): Italian personal home automation community with guides, ideas, and forum
- The Home Assistant Creator Network: https://partner.home-assistant.io/creators
  - [Smart Home Junkie](https://www.youtube.com/c/smarthomejunkie)
  - [Everything Smart Home](https://www.youtube.com/c/EverythingSmartHome)
  - [KPeyanski](https://www.youtube.com/kpeyanski)
  - [SlackerLabs](https://www.youtube.com/c/SlackerLabs)
  - [Mark Watt Tech](https://www.youtube.com/c/MarkWattTech)
<br />
<br />


---

## Bonus A - Telegram notifications & `!secret`

Audience check: how many people use Telegram?

HA natively supports Telegram via the [Telegram integration](https://www.home-assistant.io/integrations/telegram).
- Use **[broadcast](https://www.home-assistant.io/integrations/telegram_broadcast/)** if you only need to *send* messages (no need to expose HA to the internet).
- Use **[polling / webhooks](https://www.home-assistant.io/integrations/telegram_bot/)** if you also want to *receive* commands from Telegram.

### 1. Create a bot & find the chat ID
1. Create a bot via [BotFather](https://core.telegram.org/bots#6-botfather) and start a conversation with it.
2. Retrieve the `chat_id`:
```bash
curl -s -X POST https://api.telegram.org/botYOUR_API_TOKEN/getUpdates | jq
```
Or open `https://api.telegram.org/botYOUR_API_TOKEN/getUpdates` in a browser.

### 2. Store sensitive values in `secrets.yaml`
Use the [`!secret` directive](https://www.home-assistant.io/docs/configuration/secrets/) so tokens stay out of `configuration.yaml`:
```yaml
# secrets.yaml
telegram_api_yellowhouse_ha_bot: YOUR_API_KEY
telegram_chatid_all_alerts: 123456789       # user id
telegram_chatid_family_alerts: -987654321   # group id (starts with -)
```

### 3. Configure the Telegram broadcast service
Add to `configuration.yaml` ([docs](https://www.home-assistant.io/integrations/telegram_broadcast/)):
```yaml
telegram_bot:
  # Using broadcast instead of polling/webhooks because we only send alerts
  - platform: broadcast
    api_key: !secret telegram_api_yellowhouse_ha_bot
    allowed_chat_ids:
      - !secret telegram_chatid_all_alerts
      - !secret telegram_chatid_family_alerts

notify:
  # Alert sent only to system admins
  - name: telegram_all_alerts
    platform: telegram
    chat_id: !secret telegram_chatid_all_alerts

  # Alert sent to all the family
  - name: telegram_family_alerts
    platform: telegram
    chat_id: !secret telegram_chatid_family_alerts
```

Test via **Developer Tools → Actions** (`notify.telegram_all_alerts`):
```yaml
action: notify.telegram_all_alerts
data:
  message: "Hello from Home Assistant!"
```

More options: [sending photos/videos](https://www.home-assistant.io/integrations/telegram/#text-message) and [grouping multiple Telegram notifications (IT)](https://indomus.it/guide/notifiche-della-domotica-home-assistant-tramite-telegram/).
<br />
<br />


## Bonus B - Google Cast, TTS & Media

### 1. Add a Google Cast device & Text-to-Speech (TTS)
Home Assistant autodiscovers [Google Cast](https://www.home-assistant.io/integrations/cast) devices on the same LAN, creating a `media_player` entity for each device.

Send a spoken message with [Google Translate TTS](https://www.home-assistant.io/integrations/google_translate/):
```yaml
action: tts.speak
target:
  entity_id: tts.google_translate_en_com
data:
  media_player_entity_id: media_player.desk_speaker
  message: "Hello from Home Assistant!"
```

To change the TTS language (e.g., to Italian — [guide (IT)](https://indomus.it/guide/far-parlare-google-home-come-sistema-di-notifica-domotica-su-home-assistant/)):
```yaml
# configuration.yaml
tts:
  - platform: google_translate
    language: "it"
```

Other TTS options ([comparison video](https://www.youtube.com/watch?v=Ys9xP6XP800)): Google Translate, Nabu Casa Cloud TTS, Alexa Media Player, Amazon Polly, Piper (local).

### 2. Play online media on Google Cast
Stream an online radio station (e.g., Virgin Radio FM) using [`media_player.play_media`](https://www.home-assistant.io/integrations/media_player):
```yaml
action: media_player.play_media
target:
  entity_id: media_player.desk_speaker
data:
  media_content_id: http://icecast.unitedradio.it/Virgin.mp3
  media_content_type: music
```

Cast a YouTube video (or a playlist by adding `"playlist_id"`):
```yaml
action: media_player.play_media
target:
  entity_id: media_player.my_chromecast
data:
  media_content_type: cast
  media_content_id: '{"app_name": "youtube", "media_id": "z-Wdaw0VRak"}'
```
Tip: check **Developer Tools → States** while casting to inspect the active `media_content_id`.

### 3. Play local media (`media_source`)
Home Assistant's [Media Source](https://www.home-assistant.io/integrations/media_source/) lets you play local audio/video files on Cast devices using the URI format `media-source://media_source/<media_dir>/<path>`.

- By default, HA OS serves files from `/media`. To upload files, install the **Samba share** add-on ([docs](https://www.home-assistant.io/more-info/local-media/add-media)).
- You can mount additional folders (e.g., a NAS share) in `configuration.yaml` ([docs](https://www.home-assistant.io/more-info/local-media/setup-media)):
```yaml
homeassistant:
  media_dirs:
    media: /media
    recording: /mnt/recordings
```

### 4. Putting it all together: Weekday kids' wake-up automation
Combines a time trigger, weekday condition, Telegram notification, TTS announcement, delay, volume control, and local MP3 playback:
```yaml
alias: "Weekday kids wake-up alarm"
description: "Plays music in the kids' room to wake them up on weekdays"
triggers:
  - trigger: time
    at: "07:40:00"
conditions:
  - condition: time
    weekday:
      - mon
      - tue
      - wed
      - thu
      - fri
actions:
  - action: notify.telegram_family_alerts
    data:
      message: "Starting kids wake-up routine"
  - action: tts.speak
    target:
      entity_id: tts.google_translate_en_com
    data:
      media_player_entity_id: media_player.desk_speaker
      message: "Time to wake up the kids!"
  - delay: "00:00:05"
  - action: media_player.volume_set
    target:
      entity_id: media_player.kids_room_speaker
    data:
      volume_level: 0.3
  - action: media_player.play_media
    target:
      entity_id: media_player.kids_room_speaker
    data:
      media_content_id: "media-source://media_source/local/morning_song.mp3"
      media_content_type: audio/mp3
  # Optional: turn on the bedroom lights after a minute
  # - delay: "00:01:00"
  # - action: light.turn_on
  #   target:
  #     entity_id: light.kids_bedroom
```
