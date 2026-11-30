# How the house works

Read this before ANY change or suggestion on the house. If a change alters how something works, update this file in the same pass.
Sources: `index.html` (install guide), `next-week.html` (half-term page), memory files, and live config read 4 Nov 2026. Where memory and live config disagreed, live config is written here and the conflict is noted.

---

## 1. What runs where

**Elysium** — hostname `elysium`, LAN `192.168.1.146`, Tailscale `100.100.73.45`. Runs everything below in Docker.

| Container | Job | Notes |
|---|---|---|
| `homeassistant` | Home Assistant Container, `:stable`, host network | Config `~/projects/homeassistant/config`. No add-on store. Never propose HA Supervised / HAOS VM / VT-x — rejected twice by Zero (13–14 Aug 2026). |
| `zigbee2mqtt` | Zigbee, Sonoff ZBDongle-P (zstack), channel 11, transmit_power 20 | `~/projects/zigbee2mqtt/`. Panel on host port 8099. |
| `mosquitto` | MQTT broker, `192.168.1.146:1883` | User `nova`; password in Z2M `configuration.yaml`. |
| `esphome` | Voice PE firmware | Configs: `home-assistant-voice-09c7c5.yaml`, `-bedroom.yaml`, `-office.yaml`, `summer-house-voice.yaml` (14 Nov 2026; hostnames max 31 chars, so not `home-assistant-voice-summer-house`). |
| `matter-server` | Matter, host network | Nothing paired to it. |
| `whisper` | STT, `small-int8`, beam 2 | `base-int8` dropped whole sentences (12 Sep 2026). |
| `piper` | Local TTS, `en_GB-alan-medium` | Nova's own voice goes through Nova's `/api/tts`, not piper. |
| `ps5-mqtt` | PS5 rest/wake | `~/projects/ps5-mqtt/`, local playactor patch. |
| `pihole` | DNS for Elysium, cosmos-hq, cosmos laptop ONLY | Not the LAN's DNS, on purpose. |
| `nginx-proxy` | `*.cognitocoding.com` hostnames | Only resolve via Pi-hole. |
| `nova` | Nova; holds `HA_TOKEN` | Nova has `ha_*` MCP tools. |

**Network (9 Nov 2026)**
- Broadband live 9 Nov 2026. Router is **the EE hub** (call it that, never "BT hub"), gateway `192.168.1.254`, Hub Manager at `https://192.168.1.254` (self-signed cert). Admin password = the old MR600 one (8 characters; it is NOT the ESPHome `wifi_password`, which fails the login). SSID `EE-MX82JZ`, same password as before.
- EE hub DHCP range widened to `.20–.253` (default started at `.146`, which blocked the old reservations). 18 "Always use this IP" reservations set 9 Nov, matching the MR600's old addresses: .40 .97 .105 .106 .107 .110 .115 .122 .146 .163 .190 .191 .213 .221 .246 .247 .250. Set in Address table → device → "Always use this IP address". A page reload logs you out; navigate with the in-page tabs.
- **Reserved 28 Nov 2026 (Zero: "make all these IPs fixed and reserved"), each read back as (Static) in the Address table:** Back door B330 `.192` (`ec:71:db:ed:09:4f`), Driveway B330 `.196` (`ec:71:db:da:6c:d2`), Side Path B330 `.42` (`ec:71:db:d6:bc:7e`), Garden Flood Light `.58` (`ec:71:db:e3:93:de`), Garage heater `.66` (`00:33:7a:6f:f3:68`), Summer House heater `.120` (`00:33:7a:70:02:6d`). Already static: Garage E1 `.38`, Summer House E1 `.49`, Summer House tablet `.176`. Script: scratchpad `eereserve.cjs <mac>...` (the recipe below, with an after-read of each row).
- **Living Room E1 Pro (28 Nov 2026):** set up by Zero, name "Living Room", `.94`, MAC `74:24:ca:a5:67:fa`, reserved on the EE hub (Static), hw IPC_NT1NA45MP, fw v3.1.0.4417_2412122130. Added to the Reolink integration directly → `camera.living_room_fluent`, `switch.living_room_privacy_mode`, `select.living_room_ptz_preset`, `sensor.living_room_ptz_pan_position`. **Faces the wall while Zero is home (Zero: "needs to turn 180 to face the wall"):** pan range 0–7360 (about 355°, measured by driving Left/Right to the stops). Presets saved over the API (`SetPtzPreset`, saves the current position): 1 "Room" = pan 3680 (how it was mounted), 2 "Wall" = pan 7360 (snapshot = blank wall). Automation `pet_cams_privacy_when_zero_home`: home → if privacy is off, select Wall, wait 25 s, then privacy on (Kitchen too); away → privacy off, wait for the preset select to come back, select Room. Gotchas: the preset select's normal state is `unknown` (it never shows the last preset), and with privacy on the select, pan sensor and HTTP login are all unavailable (`LoginPrivacyModeError`). Home leg proven (trace: Wall 16:19:50, privacy on 16:20:15; pan 7360, snapshot a wall). Away leg not run yet (needs Zero to leave).
- **Kitchen E1 Pro (28 Nov 2026):** set up by Zero (it dropped once, he re-found it), name "Kitchen", `.112`, MAC `74:24:ca:9f:cd:28`, reserved (Static), hw IPC_NT1NA45MP. Found as a new "E1" row in the EE hub Address table (it wasn't in `ip neigh` yet). Same as the Living Room: Reolink entry "Kitchen" → `camera.kitchen_fluent`, `switch.kitchen_privacy_mode`, `select.kitchen_ptz_preset`; pan range 0–7360; presets 1 "Room" = pan 2355 tilt 0 (re-saved 28 Nov 2026 19:59: the 3680/tilt 750 one was half ceiling, half the wall next to it; 2355/0 shows the whole kitchen, worktops, cooker and floor), 2 "Wall" = 6162 (re-saved 28 Nov 2026 19:51: Zero said 7360 was about 45° off the wall, a snapshot there showed a corner; 6162 is plain wall. Re-save = privacy off + automation off, `Left` until the pan reads the target, `SetPtzPreset` id 2, automation back on). `pet_cams_privacy_when_zero_home` now loops `repeat.for_each` over `living_room`, `kitchen` (privacy switch, preset select, pan sensor built from the name; a camera with no switch is skipped). Dashboard cards "Living Room" (`camera.living_room_fluent`) and "Kitchen" (`camera.kitchen_fluent`) added to the 55 Ark Royal view on all five tablet dashboards (28 Nov 2026, Zero); grey while Zero is home (privacy on). Proven 16:40: Kitchen at Room (pan 3680) → trigger → Wall 16:40:03, privacy on 16:40:28; Living Room already on → no move. Lounge tablet: the old "Garage camera — the Ring Stick Up Cam…" markdown note under the Front Door card removed (28 Nov 2026, Zero; it was only on lounge-dash).
- **Front Door D340B doorbell (28 Nov 2026, Zero: "online now"):** Reolink name "Front door", model D340B, hw DBB_NT19DNO34MPW6DBB3, fw v3.0.0.6555_26052802, UID 9527000OX5ZRVUDP, house Wi-Fi 5 GHz `.41`, MAC `f8:d8:11:79:85:3a`, reserved (Static). Battery, no RTSP (ports 80/443/554/9000 closed while asleep), so the B330 route: Reolink entry "Front door" (Baichuan login works: battery `sensor.front_door_battery_3`, motion/person/visitor binary sensors; `camera.front_door_snapshots_fluent` enabled + hidden), Neolink camera `frontdoor` (`stream = "subStream"`, idle_disconnect, pause on_client; toml backup `.bak-20261128-frontdoor`), Generic camera entry "Front Door (Neolink)" → `camera.front_door` on `rtsp://127.0.0.1:8564/frontdoor/sub` (H.264 720×720 + audio) with the snapshot entity as still image. Generic flow over REST: `POST flow {"handler":"generic","show_advanced_options":true}` → `{stream_source, still_image_url, advanced:{framerate:2, verify_ssl:false, rtsp_transport:"tcp"}}` (`use_wallclock_as_timestamps` is rejected) → `{"confirmed_ok":true}`; then rename the entity from `camera.127_0_0_1`. Proven: frame grab 17:26, `camera_proxy` 200, HLS playlist `avc1.640029`. **Mounted 29 Nov 2026** (Zero: "the doorbell is attached"; snapshot 11:55 shows the drive). **On the tablets (29 Nov 2026, Zero: "replace the Ring doorbell on the tablets with the new Reolink doorbell"):** every Ring doorbell card, badge and tile on all seven dashboards (bedroom, hall, kitchen, lounge, office, summer-house, wall-panel) now uses the Reolink: camera cards and "55 Ark Royal" badges → `camera.front_door`, doorbell battery → `sensor.front_door_battery_3`, wall-panel volume → `number.front_door_doorbell_volume`, summer-house "Last ring" → `binary_sensor.front_door_visitor` showing last changed. Every Ring-app tap (`com.ringapp.fire`) is gone, including the Office and Lounge Pet Cam cards; a tap now opens HA's own camera view. `kioskAppWhitelist` cleared on all six Fully tablets (was `com.ringapp.fire`). Script: scratchpad `doorswap.py`, backups `lovelace-bak/<dash>-reolinkdoor.json` (not kept). Proven: Hall tablet Fully screenshot shows the Reolink picture + battery 100 %. Ring app uninstall can't be done from Elysium: ADB (5555) is closed on every tablet and Fully's REST has no uninstall, so it's done on each tablet by hand. **No streaming except motion and ring (29 Nov 2026, Zero: "we don't want it streaming all the time, just motion detection and ring"):** the tablet cards were waking the battery doorbell every 10 s (each `camera_proxy` returned a fresh frame in 0.3 s, OSD 12:02:31 → 12:02:51). Now automation `front_door_picture_on_motion_or_ring` saves one picture (`camera.snapshot` of `camera.front_door_snapshots_fluent`) when `binary_sensor.front_door_motion` / `_person` / `_visitor` goes on, to `/config/doorbell/front_door_last.jpg`. A local_file camera "Front Door Last" (`camera.front_door_last`, entry `01M8KK0YXPWQ17SMAVAKS3FZKR`) shows that file, and every doorbell card and badge on the seven dashboards uses it (`camera_view: auto`; the camera subviews were `live`). Tapping a card opens `camera.front_door` (`tap_action: {action: more-info, entity: camera.front_door}`), so live video only runs while someone has it open. The picture is NOT in `www`: HA is public at homeassistant.cognitocoding.com and `/local/` needs no login. `configuration.yaml` got `homeassistant: allowlist_external_dirs: [/config/doorbell]` (backup `.bak-20261129-doorbellsnap`), applied with `homeassistant.reload_core_config`, no restart. `/media` is not mounted, so files there vanish on a rebuild. Proven: manual trigger rewrote the file 12:04:24; Hall tablet screenshots 40 s apart both show 12:04:23. Backups `lovelace-bak/<dash>-doorlast.json` (not kept). **Ring doorbell disabled 29 Nov 2026** (Zero: "disable the ring doorbell now"): device "Front Door" Doorbell 3 Plus `f340df2b735fce24be3fd37fa9afb24c` → `disabled_by: user` (never delete: Ring re-adds deleted ones); all its `_2` entities are gone from HA (`camera.front_door_live_view_2` 404).
- **Everything reserved, 28 Nov 2026 (Zero: "everything should be on reserved IPs because of the automations"):** the remaining 20 DHCP rows reserved at their current address and read back (Static): Echo 4th `.125`, Echo Show 8 `.85`, iPad `.73`, Sox litter box `.216`, Ring cams `.119 .150 .207 .114 .47 .154`, iPhone `.117`, phones `.129 .75 .172`, WIN-466Q0ETPECF `.135`, `.50` (`e0:72:a1:73:86:48`), Cosmos-HQ `.124`, `.100` (`7e:ce:cf:42:77:1d`), EE boosters `.206` / `.181`. Address table after: 51 Static rows; the only others have no IP (Elysium's dongle, three 0.0.0.0 random-MAC phones). Every `192.168.1.x` in HA config entries, HA yaml, ESPHome and Neolink was checked against it: all reserved except Bedroom 2 Ceiling Fan `.116` (tuya_local), which was off and missing from the hub's table, so it can't be reserved until it is switched on. PlayStation TV `.65` (`38:9b:73:4c:0f:15`): Zero switched it on 28 Nov 2026 21:36 and the hub showed it already **Static** at `.65` (it only drops out of the table while the TV is off at the wall). The other Hisense row, "Hisense Smart TV" `.244` (`d4:0a:dc:b6:fa:e4`, DLNA name "Bedroom TV", HA `media_player.bedroom_eris_tv_bedroom_tv`), is not the PlayStation TV and not the bedroom TV; Zero says the PlayStation TV is the only Hisense. 28 Nov 2026: probably **Salia's TV** (Bedroom 2; Zero: "Salia has a TV in his room so maybe it's that"); not a Fire Stick (ADB 5555 closed, VIDAA 36669 open, `brand=his`). Zero: Salia's TV has never been connected to HA. HA added `.244` by itself from network discovery (dlna_dmr entry "Bedroom TV", source `ssdp`, 14 Aug 2026). Renamed `media_player.salia_tv` (area Bedroom 2), then the entry **disabled** 28 Nov 2026 (not deleted; nothing uses it). The "Bedroom TV" tiles on bedroom-dash (Master Bedroom) and wall-panel (Sound) had pointed at it; now `media_player.bedroom_jvc_fire_tv`. Lounge: Philips + Lounge Fire Stick `.97` (`media_player.lounge_fire_stick`). (`.123` is only the Summer House heater's old data host; its options use `.120`.) New device = reserve it the same day.
- Reserved since (static on the hub, read 14 Nov 2026): PS5 `.46`, PlayStation TV `.65`, Lounge Voice `.246`. Added 14 Nov 2026 at their current addresses: Summer House Voice `.72`, Kitchen Voice `.157`, Bedroom Voice `.99` (was `.153`; HA's esphome entry already follows `.99`), Bedroom TV Hisense `.244`. Not seen on the hub: `.215` (98:e7:f4:a7:78:75).
- **Reserving on the EE hub from Elysium:** Playwright (if the MCP is down, the `playwright` package in `~/.npm/_npx/e41f203b7505f1fb/node_modules/` works from a headless node script; pass the password in an env var), a new browser context with `ignoreHTTPSErrors:true` (self-signed cert), `https://192.168.1.254` → Advanced settings → password (the old MR600 admin password; feed it to the page from a throwaway `127.0.0.1` server, never paste it into code) → Address table. Wait about 8 s for the device list, click the button containing `MAC Address: <mac>`, flip `#toggle_switch` to YES, `#save`. To change the IP as well: `#single_device_ip_address_ip_address_button`, fill `#single_device_ip_address_key_3` with the last octet, then `#single_device_ip_address_ip_address_ppopup_set_btn`. Read back `Always use this IP address: YES`.
- Lounge fan `.213`: 0% loss over 30 pings on 9 Nov (was 27% on the 4G router).
- **EE hub 2.4 GHz pinned to Channel 11 (23 Nov 2026, Zero).** It was on "Smart (Channel 1)", on top of Zigbee channel 11. Route: same Playwright login → Advanced settings → click `EE-MX82JZ` (Advanced wireless; the page takes about 25 s to load) → `#channels_two_point_four_value_multiple_option` → `#select_Channel11` (`check({force:true})`) → `#channels_two_point_four_value_multiple_option_selector_set` → `#save` → `Yes` on "Are you sure?". The page still shows the old channel straight after saving; reload to read it back. The only options are Smart, 1, 6 and 11, with no channel-width setting. After the change, an `iw` scan from the dongle showed the hub BSSID `b8:6a:f1:6b:96:02` on 11 and both boosters (`0a:f8:7e:37:5c:43`, `6e:70:56:68:e5:5c`) on 6, which is clear of Zigbee 11. The boosters pick their own 2.4 GHz channel. The only channel-1 network left is a neighbour's Sky Q box (`SKYN8SE9`, -86 dBm). The 5 GHz rescan moved to Smart (Channel 100). The Kitchen Voice PE rejoined within a minute; the fans and the other Voice PEs never dropped.
- **EE hub event log** (Advanced settings → Technical log → Event log): it starts at the hub's last reset (18 Nov 2026 16:21) and shows about 20 rows a page, oldest first. Page through with `Next` in the same Playwright login as the Address table. It logs only "Device <MAC> connected over Wi-Fi" for devices on the hub itself, plus interface up/down. It never logs disconnects, and devices that rejoin through a booster don't appear. Name a MAC from Address table → button text. 22 Nov 2026 17:25–17:27 (Kitchen Voice PE and Lounge fan drop): no hub restart, no WAN drop, and no row for either device, so they most likely rejoined through a booster. The boosters have no log we can read from here.
- Before 9 Nov: TP-Link Archer MR600 (4G) with a Poynting XPOL-2-5 antenna, gateway `192.168.1.1`, same SSID.
- TP-Link RE505X extender added downstairs 3–4 Nov 2026, same SSID.
- MR600 2.4 GHz is pinned to channel 11 / 20 MHz, auto-channel off (3 Nov 2026). Channel 1 sat on top of Zigbee channel 11 and broke the Bedroom 3 valve. Set the RE505X and the future broadband router the same way.
- 21 DHCP reservations on the MR600 (3 Nov 2026). Admin login is through the `tplinkrouterc6u` lib, username `admin`.
- Elysium has no Wi-Fi of its own. It is online through an Alfa AWUS036AXM USB dongle (`mt7921u`, interface `wlx00c0cab9c757`). The dongle MUST sit in a black USB 2 rear port; on USB 3 it never comes up. Since 18 Nov 2026 the dongle is backup only: it takes a DHCP address (`.151` on 18 Nov), route metric 600, and the cable is primary.
- Elysium is in the Garage (Zero, 14 Nov 2026). Plan: a second **EE Smart WiFi booster** (ordered 14 Nov 2026) goes in the Garage, which is halfway between the hub and the summer house. Elysium gets wired into the booster's Ethernet port, which ends its reliance on the dongle, and the booster covers the summer house. On cutover: reserve `.146` on the EE hub for `eno1` MAC `c8:7f:54:5d:29:cd`, take the dongle out of the default route, and stop `wifi-watchdog` (it re-plugs the dongle and reboots on its rules).
- The Garage EE booster is live (seen 18 Nov 2026): `0a:f8:7e:37:5c:43` (2.4 GHz, channel 1) / `06:f8:7e:37:5c:42`, about -54 dBm at Elysium. Elysium's dongle joined it and gets the EE hub (`.254`) as gateway. Wired 18 Nov 2026: `eno1` has carrier at 1000 Mb/s, holds `.146` from the EE hub, and is the default route (metric 100, dongle 600); HTTPS out over `eno1` returns 200, and the dongle sits at -28 dBm on the booster. Cutover done 18 Nov 2026: the EE hub already had `.146` reserved for `eno1` (Address table → "Asus Device" → Always use this IP address: YES). The fixed `.146` was taken off the dongle in `/etc/netplan/60-wifi.yaml` (backup `60-wifi.yaml.bak-20261118`), live with `ip addr del 192.168.1.146/24 dev wlx00c0cab9c757`. Before that, `.146` sat on both interfaces and pings out over the cable got nothing back. After: 0% loss to `1.1.1.1` over `eno1`, HA on `.146:8123` answers, Voice PEs answer. `wifi-watchdog.timer` stopped and disabled.
- **Garage switch (25 Nov 2026, Zero):** TP-Link unmanaged switch. Port 5 = the cable from the EE hub (the one that used to go straight to Elysium), port 1 = Elysium `eno1`, port 2 = Reolink Home Hub. Checked after: `eno1` 1000 Mb/s full duplex, still `.146`, default via `.254`; 0% loss to the EE hub and `1.1.1.1`. The Reolink Home Hub took `.128` by DHCP (MAC `ec:71:db:cb:0d:4c`, Reolink OUI), 0.3 ms from Elysium, only port 9000 open (HTTP/HTTPS/RTSP are off until switched on in the Reolink app). Login: user `admin`, password in HA `secrets.yaml` as `reolink_hub_password` (Zero, 25 Nov 2026). Proven 25 Nov with `reolink_aio.api.Host(...).get_host_data()` inside the `homeassistant` container: model Reolink Home Hub, hardware BASE_WENNT6NA5, firmware v3.3.0.601_26082942, UID 9527000O6MOM1DY5, HTTPS 443. Reserved on the EE hub 25 Nov 2026, released again the same evening when the hub was cleared to sell. Elysium lost power during the swap and came back at 17:44:50; every house container came back by itself. **27 Nov 2026:** hubs going back, so port 2 is empty; only the EE hub cable and Elysium are on it. Zero is keeping it for spare wired ports.
- **A TP-Link "Archer" router outside the house (the MR600 is not in this house, Zero 18 Nov 2026) reaches Elysium at about -85 dBm.** 18 Nov 2026 16:41 it was seen broadcasting `EE-MX82JZ` with its own DHCP (gateway `192.168.1.1`, BSSID `b8:fb:b3:43:10:43`, web page says "Archer"). Elysium roamed onto it and lost every house device and the EE hub. Fix from Elysium: `sudo wpa_cli -i wlx00c0cab9c757 bssid_ignore b8:fb:b3:43:10:43` then `sudo wpa_cli -i wlx00c0cab9c757 roam <booster BSSID>`; check `ip route` shows `via 192.168.1.254`. The ignore is lost on a wpa_supplicant restart or a dongle re-plug.
- The upstairs EE booster is `6e:70:56:68:e5:5c` (2.4 GHz channel 1, channel 6 since 23 Nov 2026, IP `.206`; WPS says "Smart Hub SH31B"). It can't move closer to the summer house. Channel 1 overlaps Zigbee channel 11 (see the channel note below).
- `/usr/local/sbin/wifi-watchdog` (timer **disabled 18 Nov 2026**, now that Elysium is on the cable; re-enable with `sudo systemctl enable --now wifi-watchdog.timer` only if Elysium goes back on the dongle):
  - No internet for 3 min → USB re-plug of the dongle.
  - Kernel logs `mt7921u ... failed:-110` (driver wedged) → forced reboot, NEVER a re-plug. A re-plug of a wedged dongle froze Elysium at 15:58 on 4 Nov 2026.
  - A re-plug that hangs for 60 s → forced reboot.
  - Hub unreachable after a re-plug → reboot, at most once per 30 min.
  - 4G outage (hub answers, no internet) → re-plug every 15 min, never reboot.
  - Alerts go to ntfy topic `elysium-ht5nauq27ayyfma`.
  - `GW` in the script was still the MR600's `192.168.1.1` until 14 Nov 2026, so any broadband outage of 8+ min would have forced a reboot. Now `192.168.1.254`; backup `/usr/local/sbin/wifi-watchdog.bak-20261114`.
- `host-scripts/ha-health.sh`, cron 08:00 → ntfy: failed integrations, Repairs, batteries <20%, and (14 Nov 2026) updates. Zigbee firmware updates are installed by it every morning; HACS updates are only reported, because they need an HA restart and that breaks Alexa. `--print` is read-only.
- **Sleeping Zigbee sensors (SNZB-02 temperature, 02LD fridge/freezer) refuse `update.install`**: Z2M logs "Device didn't respond to OTA request". Fix: `mosquitto_pub -t zigbee2mqtt/bridge/request/device/ota_update/schedule -m '{"id":"<name>"}'` (Z2M 2.13). The sensor updates itself on its next wake. Undo with `.../ota_update/unschedule`. Done for all nine 14 Nov 2026. Mains devices (TRVZB) take `update.install` fine. Kitchen and Hall Temperature (SNZB-02B) were still on 4101 on 17 Nov 2026; Z2M logs `Handling of poll check-in ... genPollCtrl.checkinRsp failed` for exactly those two, so they wake but miss the reply. Re-scheduled 17 Nov 2026 (`state.json` → `update.state: scheduled`). If they are still on 4101 after that, the schedule is not the fix. 18 Nov 2026: still 4101 and still `scheduled`, while both report normally (battery 100 %, linkquality 84–114, readings every few minutes). So the schedule is not the fix; don't re-queue it again. They work fine on 4101; the update only improves battery life. 19 Nov 2026: both on 4103 (`update.kitchen_temperature` / `update.hall_temperature` installed = latest = 4103), so the schedule did get through in the end; give a stuck sleeper a few days before calling it failed. **TRVZB firmware takes a while:** one valve alone is about 28 min (6645 chunks); all five at once (5124 → 5129, 22 Nov 2026) run side by side and Z2M estimated 50–70 min each. The daily run has a 45 min timeout, so it starts them and reports them as in progress; check later with `update.*_radiator` `installed_version`.
- **HA errors are in `config/home-assistant.log`, not `docker logs`** (docker logs is empty). `sudo grep -E "ERROR|CRITICAL" ~/projects/homeassistant/config/home-assistant.log`.
- **A Repair that names a service the automation no longer uses is stale.** Check the automation config, then clear it with HA's own fix flow: `POST /api/repairs/issues/fix {"handler":"automation","issue_id":...}`, then `POST /api/repairs/issues/fix/<flow_id> {}`. Two smoke-alert ones cleared 14 Nov 2026.
- **Zero's presence (25 Nov 2026):** `person.eris_taylor` follows ONLY `device_tracker.mobile` (Zero's phone, HA app entry "Mobile"). It used to include `device_tracker.lounge_ft` and `device_tracker.tablet_bedroom`, which are always at home. Changed with websocket `person/update`. Background location switched on by Zero 25 Nov 2026 22:2x (HA app → Settings → Companion app → Manage sensors → Background location, allow all the time): `device_tracker.mobile` went `unknown` → `home` (GPS accuracy 100 m). Battery sensors re-registered as `sensor.mobile_a57_*`. Planned use: E1 Pro Privacy Mode in Kitchen + Lounge while Zero is home (camera turns to a wall position set in the Reolink app; HA `switch.*_privacy_mode`).
- Zero's phone notify service is `notify.mobile_app_mobile` (renamed from `mobile_app_mobile_a57` when the app re-registered; the smoke alert was pointed at the old name until 14 Nov 2026). If a Repair says `service_not_found notify.mobile_app_*`, check `get_services` for the current name.

**If Elysium is down, these still work**
- Edge-mode lights from the wall: Kitchen 1 and 2, stairs bottom and top, Garage.
- Bedroom 2 and 3 wall switches (plain power), and the fans' own remotes.
- Smoke and CO alarms. They interlink by radio and need no server.
- Heater frost stats (Garage, summer house).
- Everything in the Tuya app.
- The Ring app and its cloud.

**If Elysium is down, these do not work**
- The Lounge and Master Bedroom wall switches. A Detach press goes Z2M → HA → tuya_local, so the rocker does nothing. Fallback is the Tuya app. Zero accepted this, 4 Nov 2026.
- Every dashboard and tablet.
- Every automation, including the smoke alert to phone and tablets.
- Voice / "Hey Nova".
- Radiator schedules and external-sensor feeds. The valves keep their last target.

---

## 2. Rooms

HA area names: Living Room (alias Lounge), Kitchen, Master Bedroom, Bedroom 2 (Salia's room), Bedroom 3 (aliases Spare Room, Ayub's Room), Hall, Garage, Summer House, Office, Front Door, Front Garden, Back Garden, Bathroom. Two more areas sit on a separate "28 Courageous" floor: 28 Courageous and Cat Shed. That floor is the old house; Marshmellow lives there.

### Kitchen
| | |
|---|---|
| Fixtures | Two plain 33 W 6000 K panels, one per rose. One 2-gang BSEED rocker. |
| Modules | `Kitchen 1`, `Kitchen 2` (ZBMINI R2) in the roses. **Edge.** Wrapped by switch_as_x as `light.kitchen_1` / `light.kitchen_2`. |
| Why | One switch drives two lights on separate cables, and there is no neutral at the switch. So there is one module per rose and one rocker per module (6 Oct 2026). One rocker cannot drive two modules. |
| Sensors | Kitchen Presence (06P), Kitchen Temperature (02B), Kitchen Cat Flap (DJT11LM), Washing Machine (DJT11LM), Fridge and Freezer (02LD probes; only the probe goes inside), Back Door Sensor (04PR2). |
| Heat | Kitchen Radiator (TRVZB): 17 °C 06:00, 14 °C 22:00. Drops to 5 °C while the back door is open. |
| Other | Sox's litter box (Tuya MINI-F, `.216`, id `bf08e10d5c72a02e3axfxr`): **tuya_local** since 27 Nov 2026 (Zero), cloud device disabled. Profile `vevor_selfcleaning_litterbox`, protocol 3.4, entities `*.sox_litter_box_*` (DP1 = `switch.sox_litter_box_auto_clean`). Child lock + main light disabled (DP 4/107 don't exist on it). `binary_sensor.sox_litter_box_problem` reads DP105 = 3 ("pressure") through a Vevor mapping: not confirmed as a real fault. Wall-panel cards moved to the local entities. PetSafe microchip flap in the back door. Voice PE **Kitchen Voice** (`kitchen_voice`, `.157`, 14 Nov 2026), live on Hey Nova. |
| Screen | Apolosign 21.5" planner `.40` → `kitchen-dash`. |

### Living Room / Lounge (the office is a desk in here)
| | |
|---|---|
| Fixtures | ycwdcz Tuya fan + light, via tuya_local at `.213` (profile `blitzwill_ceilingfanlight`). Two 1-gang 2-way rockers (two doors). |
| Module | `Lounge Fan Module` (ZBMINI R2). **Detach**, power-on behaviour `on`. |
| Why | Cutting power drops the smart fan off Wi-Fi. Detach keeps mains on the fan, and the rocker only sends `toggle`. NEVER switch it to Edge. |
| Sensors | Lounge Presence (06P, sensitivity high, timeout 300 s), Lounge Temperature (02B). |
| Heat | Living Room Radiator: 18 °C at 10:00, 16 °C at 22:00 ("dog only"). Zero turns it up on the tablet. |
| Tablets | Lounge `.163` → `lounge-dash`, on `Lounge Tablet Socket` (MINI-ZB1GS) for 80/40 charging. Office `.190` → `office-dash`, on Zero's desk. |
| TVs | Philips 55OLED760 `media_player.lounge_tv` / `remote.lounge_tv` (`.191`) plus Lounge Fire Stick (`.97`). Hisense 43" "PlayStation TV" (`.65`) plus PS5. Names checked 28 Nov 2026: both right. The lounge tablet's "Do not disturb" tile was on the JVC Fire TV's Alexa (`switch.lounge_tv_do_not_disturb`, Alexa name "Eris Bedroom TV"); now on the Lounge Fire Stick's (`switch.eris_s_fire_tv_do_not_disturb`), and the JVC's Alexa switches renamed `switch.bedroom_jvc_fire_tv_*`, area Bedroom. TV sockets are permanent live, never on a module. |
| Voice PE | **Lounge Voice** = the old Kitchen unit `home_assistant_voice_09c7c5` (`.246`), moved to the Lounge/office desk (Zero, 14 Nov 2026). HA device renamed and set to Living Room; entity IDs kept as `*_09c7c5_*`. Unmuted 14 Nov 2026. Wake word sensitivity raised to **Moderately sensitive** 14 Nov 2026 (Zero: "doesn't pick up very well"); the others stay Slightly. Whisper heard it clearly whenever it did wake. |

### Master Bedroom
| | |
|---|---|
| Fixtures | CHANFOK 16" fan + light, tuya_local `.106` (Yunlong profile; the Chanfok profile wants DP 53, which this unit never sends). 1-gang 1-way rocker. |
| Module | `Master Bedroom Fan Module`. **Detach**, power-on `on`. Same reason as the Lounge. |
| Sensors | Master Bedroom Presence (06P), Master Bedroom Temperature (02B). |
| Heat | 20 °C at 06:00, 14 °C at 09:00 — he sleeps cold. |
| Tablet | `.247` → `bedroom-dash`. Charges from the bed's USB; no socket, no module. |
| TV | Bedroom Fire Stick 4K (`.250`). JVC Fire TV (`media_player.bedroom_jvc_fire_tv`, `.221`, confirmed by Zero 28 Nov 2026). `media_player.bedroom_eris_tv_bedroom_tv` is unavailable. |
| Voice PE | `bedroom_voice` (`.99`, reserved). Zero unplugged it in early Nov because it went off in the night (cause unknown; history gone). Plugged back in 14 Nov 2026: Hey Nova, Nova, Slightly sensitive, aggressive. If it fires at night again, get the time from Zero and read `docker logs -t whisper` for what it heard. |

### Bedroom 2 (Salia's room — Salia is he/him)
| | |
|---|---|
| Fixtures | CHANFOK fan + light, tuya_local; options host `.110` overrides data host `.116`. |
| Module | `Bedroom 2 Fan Module`. **Plain power — detach off (4 Nov 2026, Zero's call).** The wall switch is plain power. The boys use the fan's own remote. |
| Why | Not in `fan_modules_always_on` or `wall_switch_fan_lights`. Never add it back. |
| Sensors | Bedroom 2 Presence (06P), Bedroom 2 Temperature (02B). |
| Heat | No valve: the bed is in the way (3 Nov 2026). |
| Tablet | Fire HD 8 on order. `bedroom-2-dash` exists. |

### Bedroom 3
| | |
|---|---|
| Fixtures | CHANFOK fan + light, Tuya **cloud** only: `light.bedroom_3_light`, `light.bedroom_3_night_light`. No `fan.` entity in HA. |
| Module | `Bedroom 3 Fan Module`. **Plain power — detach off (4 Nov 2026).** Same as Bedroom 2. |
| Sensors | Bedroom 3 Temperature (02B). Presence still to place. |
| Heat | Bedroom 3 Radiator (TRVZB, on the room sensor). **Gets no hot water (16 Nov 2026).** Checked by Zero: valve pin under the Sonoff head moves freely; lockshield (brass spindle, new plastic pipe side) turned fully open; both pipes cold to the floor. The plumber moved it without lifting floorboards: plastic pipe along the skirting, a plain grey push-fit elbow behind the bed (no valve in it). 17 Nov 2026: the boiler ran 06:25–08:20 (hall valve 15 → 19.5 °C) while the Bedroom 3 valve called at 26 °C, and the room stayed flat at 12.7–13.2 °C. So no flow even with the boiler firing = air trapped in the new pipe. Bled 17 Nov 2026 (Zero): water straight away, no air in the radiator. So the blockage is in the new pipe run or the valve body, not the radiator. Waits for the same plumber (off sick 17 Nov 2026); Zero doesn't want a different one. He's back and looks at it Friday 27 Nov 2026, the same visit as the new boiler. 17:25 same day: hall valve back at 19.5 °C (boiler firing), Bedroom 3 room still 13.3 °C. How to check from Elysium: room-temperature history of `sensor.hall_radiator_local_temperature` shows when the boiler fired; compare `sensor.bedroom_3_temperature_temperature` over the same window. |
| Tablet | On order. `bedroom-3-dash` exists. |

### Hall and stairs
| | |
|---|---|
| Fixtures | Two plain LED lights. Bottom plate is 2-gang 2-way; top plate is 1-gang 2-way. |
| Modules | `Stairs Bottom Light`, `Stairs Top Light`. **Edge.** switch_as_x lights. |
| Why | One module per light, so the house can switch the bottom one alone (the doorbell-after-dark automation). No Hue anywhere since 8 Oct 2026. |
| Sensors | Front Door (04PR2), Hall Temperature (02B). Hall and landing presence still to place. |
| Safety | Ei3016 smoke alarms in the hall and on the landing. Ei3018 CO alarm downstairs by the boiler. All on radio interlink. Ei428 relay → `Smoke Alarm Relay` ZBMINI (detach on, reports only), area Hall. |
| Heat | Hall Radiator runs the same program as the Optimum wall thermostat every day: 05:15 19.5 °C, 09:30 18, 16:30 19, 22:30 14, from HA automation `hall_radiator_schedule` (27 Nov 2026). The valve was never really in auto (it sat in `heat` at 19–19.5 all day), so its own weekly schedule never ran. Change the wall thermostat, the automation and the tablet Schedule card together. Drops to 5 °C while the front door is open. Cold radiator while its smart valve shows 100 % open and calling = lockshield (capped valve, other end) closed: open it anticlockwise fully. The hall one was seized shut until 16 Nov 2026. |
| Tablet | `.122` → `hall-dash`. Fully Plus licensed 3 Nov 2026. Locked upside-down (power lead at the bottom, Zero's choice, 4 Nov 2026): `forceScreenOrientation=3` (Reverse Portrait, value read off Fully's own settings page) + `forceScreenOrientationGlobal=true` so the Ring app follows. |

### Garage
| | |
|---|---|
| Fixtures | CHANFOK fan/light (29 Oct 2026), on module `Garage Light`, detach **off** (Edge). The fan is not in the Tuya app yet. It came in via the Chanfok Smart app and has to be re-paired in Tuya. |
| Conflict | The rule says a smart fitting → Detach. The install page says "if a smart fitting goes in it becomes Detach". Live is Edge. Unresolved: do not change it without Zero. |
| Sensors | Garage Temperature (02WD sealed), Garage Back Door Sensor (04PR2), Garage Door up-and-over (04P), Garage Presence (06P `0x8c73dafffef60445`, 26 Nov 2026, sensitivity high, timeout 300 s) — it drives the garage screens' power (back door on, presence clear → 60 s countdown → off). |
| Heat | Devola wall heater with its own frost stat (Zero set it to anti-frost mode 16 Nov 2026), on a permanently live fused spur (Always On, no module). **tuya_local since 27 Nov 2026** (Zero plugged it back in): `.66`, id `bfcd9b736d1ef2e38fhubi`, protocol 3.5, profile `devola_intelligent_heater`, entry "Garage Heater" → `climate.garage_heater_2` (area Garage). Cloud device "Garage heater" disabled; nothing referenced `climate.garage_heater`. **A power cut drops it to off/eco** (found off, 24 °C, `low` after the plug-in). Anti-frost is DP4 = `af`, which the profile doesn't map (it sends `antifrost`, which the heater ignores), so set it from the HA container: `tinytuya.Device(id, host, local_key, version=3.5).set_value(4,'af')` (key in the tuya_local entry). Read back: DP1 True, DP2 5, DP4 `af`. 28 Nov 2026: after an outage it came back at 10:49 as off / 24 °C / `low`, set at the unit (no HA user). Put back with tinytuya `set_value(1,True)` + `set_value(4,"af")` → dps `{1: True, 2: 5, 4: "af"}`. |
| Boiler | The Potterton combi is in the Garage (Zero, 16 Nov 2026), and so is Elysium. Shows E1 lockouts. The display only ever shows `E1`, nothing more (Zero, 17 Nov 2026). On Potterton, E1 = the boiler reads low pressure. 16 Nov 2026: hit 3 bar hot after cold top-ups, so the relief valve (copper pipe → tundish → garage drain, not the condensate) dumps water and pressure falls again. Expansion vessel suspected: Gas Safe engineer. Until then: top up only to 1 bar cold, never more. 17 Nov 2026: E1 several times in the day with the gauge at 1 bar (Zero), so not low pressure. Not a frozen condensate either: outside 6.8–7 °C, Garage 6.6–7.9 °C. E1 with the gauge at 1 bar = the boiler's own pressure sensor disagrees with the gauge. Zero's plumber is also his Gas Safe engineer (off sick 17 Nov 2026); one visit covers the E1, the expansion vessel and Bedroom 3. No other engineer (Zero). Until then: reset on E1, gauge at 1 bar. 24 Nov 2026: boiler dead with **E20** (Zero). On Potterton/Baxi, E20 = central heating flow thermistor (NTC sensor) fault: a sensor or its plug, not pressure. Not frost: the Garage was at least 6.4 °C overnight. The hall valve read 13.7 °C at 08:46, so there's no heat. One reset, then it's the same Gas Safe engineer. **New boiler going in Friday 27 Nov 2026** (Zero, 24 Nov), fitted by his plumber, who is back at work. The E1, the E20 and the expansion vessel all go with the old boiler. After the fit, check that the Optimum thermostat still fires the new boiler (hall valve temperature rises during a program slot) and note the new make and model here. |
| Camera | Ring Stick Up Cam, `camera.garage_live_view`. |
| Tablet | To buy (server desk). |

### Summer house (stays a summer house — 27 Oct 2026)
| | |
|---|---|
| Fixtures | No lighting circuit and no module. Two FULEN battery motion lights (to buy), not in HA. No fan: the roof is too low. |
| Heat | Devola 2.5 kW on a 13 A plug into a socket (no spur). Its own thermostat holds 5 °C with the server down. |
| Sensors | Summer House Temperature (02WD), Summer House Door Sensor. |
| Other | Solar Ring camera to buy. Fire HD 8 on order. Air con: only a 5,000 BTU unit is ever permitted (4.46 m² room). |

### Outside and other
- Back Gate 04P in a weatherproof case. It reaches the network via the Garage module. Check the seal when the battery is changed.
- Ring at the house: Front Door doorbell (`_2` entities, Doorbell 3 Plus; **disabled 29 Nov 2026**, replaced by the Reolink D340B), Backdoor, Path, Garden, Lounge Pet Cam, and `camera.office_live_view` (named "Summer House Live view"). That last one IS the summer house camera: its snapshot shows the summer house inside (9 Nov 2026).
- 20 Nov 2026 (Zero): new battery in the Backdoor camera, and solar panels fitted to Backdoor and Path. `sensor.backdoor_battery` went 20 → 94 % (09:30), Path read 68 %. HA's Ring integration has no solar or charging entity, so watch charging through the battery %.
- 28 Courageous (old house): **retired 28 Nov 2026 (Zero: "just Marshmellow collar")**. Ring devices 28 Front Door (`camera.front_door_live_view`, no `_2`), 28 Spotlight and 28 Marshmallow are disabled in HA (disable, never delete: Ring re-adds deleted ones). The "28 Courageous" badge and `cameras-28` page are off all five dashboards; automation `front_door_motion_show_cameras` deleted. Only Marshmellow's Tractive collar (`device_tracker.marshmellow`, `sensor.marshmellow_tracker_battery`) stays. The house doorbell keeps `_2` ids. Pantheon task #1859 closed.

---

### Cameras (Reolink, plan 27 Nov 2026 — no hubs; this table is the plan; change it here first)

**How it connects (27 Nov 2026, Zero: return both hubs):** no Reolink hub. Every camera is on the house Wi-Fi `EE-MX82JZ`. Elysium records them all to the Seagate SkyHawk 4TB fitted inside Elysium (3 spare SATA ports, case bay not checked). Battery cameras: **Neolink** on Elysium wakes each one and turns it into an RTSP stream (proven on Side Path 27 Nov). Plug-in E1 Pros: their own RTSP (off from the factory, switched on from Elysium). Recording and motion clips: free self-hosted software on Elysium (record-on-motion not tested yet). HA shows them. Away from home: phone → Tailscale → HA. No cloud: block internet for the cameras on the EE hub after firmware (Access control, not checked yet).

| Where | Device | Power | Network | Clips go to | Needs | Replaces | Why |
|---|---|---|---|---|---|---|---|
| Garage | Elysium + Seagate SkyHawk 4TB ST4000VX015 | Mains | Ethernet, switch port 1 | The 4TB disk | SATA data + power cable inside Elysium (not checked) | Home Hub + Home Hub Pro (both returned) | Free software instead of a hub; the B330s don't work with either hub. |
| Front Door | D340B battery doorbell, white (hw `DB_560MIXDB32M35DBB14MP`) | Battery | House Wi-Fi | Elysium 4TB | Chime without a hub: not checked. Neolink on it: not tested | Ring Doorbell 3 Plus | Same route as the B330s. |
| Backdoor | Argus B330 + solar (hw BIPC_NT1BNO25MPW5C13V2), `.192` | Battery + the larger Ring solar panel through a Ring-to-USB-C adapter (Zero, 27 Nov 2026; 70 % when it went on) | House Wi-Fi 5 GHz | Elysium 4TB | Neolink | Ring Backdoor | Neolink proven on the same hardware. |
| Side Path | Argus B330 + solar (same hw), `.42` | Battery + the larger Ring solar panel through a Ring-to-USB-C adapter (Zero, 27 Nov 2026) | House Wi-Fi 5 GHz | Elysium 4TB | Neolink | Ring Path | Proven: 15 s recorded on Elysium. |
| Drive | Argus B330 + solar (same hw), `.196` | Battery + solar | House Wi-Fi 5 GHz | Elysium 4TB | Neolink | — (new) | Same hardware. |
| Back Garden | Solar Floodlight Cam (hw BIPC_NT17BNO24MPW5F10V1), `.58` | Battery + built-in solar + a second solar panel (Zero, 27 Nov 2026) | House Wi-Fi | Elysium 4TB | Neolink (proven 27 Nov 2026; Zero saw it go live on his phone) | Ring Garden | Same route. |
| Garage | E1 Pro (hw IPC_NT1NA45MP), `.38` (reserved) | Plug | House Wi-Fi | Elysium 4TB | RTSP switched on | Ring Stick Up Cam | Plug-in: can stream all day. |
| Summer House | E1 Pro (same hw), `.49` | Plug | House Wi-Fi (Garage booster) | Elysium 4TB | RTSP switched on | Ring "Summer House" (`camera.office_live_view`) | Same. |
| Kitchen | E1 Pro (pet cam) | Plug | House Wi-Fi | Elysium 4TB | RTSP switched on | — (new) | Same. **Off while Zero is home** (Zero, 27 Nov 2026), same as the Lounge one: a blank Kitchen camera card while he is in is normal, not a fault. Done by automation `pet_cams_privacy_when_zero_home` (Zero's phone via `person.eris_taylor`: home → privacy on, away → off; also at HA start and every 15 min). **Name the camera "Kitchen" / "Lounge" in HA when adding it** so its switch is `switch.kitchen_privacy_mode` / `switch.lounge_privacy_mode`. |
| Lounge | E1 Pro (pet cam) | Plug | House Wi-Fi | Elysium 4TB | RTSP switched on | Ring Lounge Pet Cam | Same. Not on `lounge-dash` (Zero's rule). **Off while Zero is home** (Zero, 27 Nov 2026), same as the Ring pet cam it replaces: a blank Lounge Pet Cam card while he is in is normal, not a fault. Done by automation `pet_cams_privacy_when_zero_home` (Zero's phone via `person.eris_taylor`: home → privacy on, away → off; also at HA start and every 15 min). **Name the camera "Kitchen" / "Lounge" in HA when adding it** so its switch is `switch.kitchen_privacy_mode` / `switch.lounge_privacy_mode`. |

**Totals:** 9 cameras (5 battery, 4 plug-in), all recorded by Elysium. Storage: 1 HDD (the 4TB SkyHawk, in Elysium). microSD cards: 0. Hubs: 0.
**Already set up:** one E1 Pro (hw `IPC_NT1NA45MP`, firmware up to date) on the house Wi-Fi at `.38`, reserved on the EE hub. It was on the old hub, which was reset, so it goes on the Pro when the Pro is in. Zero named it "Garage" (EE hub Address table, 26 Nov 2026): it is the Garage E1 Pro. Summer House E1 Pro set up by Zero 26 Nov 2026: house Wi-Fi `.49`, MAC `74:24:ca:a5:c2:24`, reserved on the EE hub (Static, YES), login `admin` + `reolink_hub_password` works, camera name "Summer House", hw IPC_NT1NA45MP, fw v3.1.0.4417_2412122130. Backdoor B330 set up in the Reolink app by Zero 26 Nov 2026: on the house Wi-Fi 5 GHz at `.192` (DHCP, MAC `ec:71:db:ed:09:4f`, EE hub row "Reolink"), login `admin` + `reolink_hub_password` works. Model "Argus Series B330", hardware **BIPC_NT1BNO25MPW5C13V2**, firmware v3.0.0.6619_26061207 (Zero: app says latest). That hardware string is NOT in Reolink's Home Hub compatibility table (B330 rows: BIPC_566MIX16M35C10F5MP / E4MP / BIPC_523MIX32M35C10A4MP); the page says battery models "currently available for sale" are supported too. Proven only when it joins the Pro. Zero emailed support@reolink.com about it 26 Nov 2026 (subject "Home Hub Pro compatibility: Argus Series B330, hardware BIPC_NT1BNO25MPW5C13V2"); waiting on their answer. Found by diffing the EE hub Address table before/after (it slept through a ping sweep). Side Path B330 set up in the Reolink app by Zero 26 Nov 2026: house Wi-Fi 5 GHz at `.42` (DHCP, MAC `ec:71:db:d6:bc:7e`, EE hub row "Reolink"), login `admin` + `reolink_hub_password` works, camera name "Side Path", same hardware BIPC_NT1BNO25MPW5C13V2 and firmware v3.0.0.6619_26061207 as the Backdoor, battery 43 %, Wi-Fi -38 dBm. Same compatibility question as the Backdoor. Driveway B330 set up in the Reolink app by Zero 26 Nov 2026: house Wi-Fi 5 GHz at `.196` (DHCP, MAC `ec:71:db:da:6c:d2`, EE hub row "Reolink"), login `admin` + `reolink_hub_password` works, camera name "Driveway", same hardware BIPC_NT1BNO25MPW5C13V2 and firmware v3.0.0.6619_26061207, battery 58 %, Wi-Fi -32 dBm. All three B330s are the same hardware. **B330s with no hub (27 Nov 2026, Zero: the B330s don't work with the hubs):** a direct B330 has no RTSP/RTMP/FLV (`reolink_aio` `supported(0,'rtsp')` False), so HA's Reolink integration can't stream it and Frigate can't read it. Port 9000 is closed while it sleeps; a Baichuan event subscription from Elysium got no motion in 10 min with Zero walking past (`events_active` False). What works: **Neolink** (`quantumentangledandy/neolink`, host network) with `uid` + `discovery = "local"` wakes it and serves RTSP; `bind = "0.0.0.0"` + `bind_port = 8564` (`bind = "0.0.0.0:8554"` silently never listens). Proven: 15 s HEVC 2880×1616 + audio recorded on Elysium from Side Path through `rtsp://127.0.0.1:8564/sidepath/main`. UIDs: Side Path 9527000OWCSF11KF, Driveway 9527000OWBU3191P, Back door 9527000OWD5D2Z89. **In HA (27 Nov 2026):** Neolink runs for good as container `neolink` (`~/projects/neolink/`, compose + `neolink.toml` mode 600 with the password, `restart: unless-stopped`, all three B330s, `idle_disconnect = true`, `stream = "both"`). HA Generic camera entries "Backdoor / Side Path / Driveway (Neolink)" → `camera.backdoor`, `camera.side_path`, `camera.driveway` on `rtsp://127.0.0.1:8564/<cam>/sub` (H.264 896×512; main is HEVC 2880×1616, which phones may not play). HLS live view proven (`avc1.640029`). **Snapshots + live fixed (27 Nov 2026, Zero: "we need a snapshot on there", "when I click they don't start live streaming"):** live failed because Neolink hung on the second viewer after the first left (ffprobe #1 6 s, #2 hung 100 s+, log `App source is closed`). Fix: `[cameras.pause] on_client = true`, `timeout = 2.1` under each camera, next to `idle_disconnect = true`; three opens in a row then took 6 s each. Snapshot: each Generic camera's still image URL is the Reolink integration's snapshot camera through HA itself, `http://127.0.0.1:8123/api/camera_proxy/camera.<back_door|side_path|driveway>_snapshots_fluent?token={{ state_attr('camera.<…>_snapshots_fluent','access_token') }}` (those snapshot entities enabled and hidden). Proven: `camera_proxy` 200 on `camera.backdoor` / `side_path` / `driveway`, HLS segments on all three, HA's go2rtc `frame.jpeg` from `rtsp://127.0.0.1:8564/backdoor/sub` 200. Ring Backdoor and Path Stick Up Cams disabled in HA (Zero: take them off). Ring Garden Stick Up Cam disabled too (27 Nov 2026, Zero). **Front Garden card (28 Nov 2026, Zero: "garage and front garden cams on 55 Ark Royal on the main dashboard"):** `wall-panel` → 55 Ark Royal view (`/wall-panel/cameras`) now has "Front Garden" = `camera.driveway`, after Front Door (added to the 55 Ark Royal view on `kitchen-dash`, `office-dash`, `lounge-dash` and `bedroom-dash` too, same day; Hall and Summer House have no camera view); Garage was already there as `camera.garage_fluent`. The Driveway snapshot gave 500 until its Reolink entry was reloaded (then 200). Screenshot proven: 8 cards, all live except Lounge Pet Cam (off while Zero is home). **Ring Garage Stick Up Cam (3rd Gen) disabled 28 Nov 2026** (Zero: "the Reolink is all set up in there now"); the Garage card on all five dashboards now shows `camera.garage_fluent` (backups scratchpad `lovelace-bak/<dash>-ringgarage.json`, not kept). The "Garage Battery 17 %" low-battery line was that Ring camera. **Garage E1 Pro back on `.38` (28 Nov 2026):** it had come up at `.114` with gateway/DNS `192.168.1.1` (`GetLocalLink`), a lease from some other DHCP server that was gone by 12:50. Only the EE hub answered a DHCP discover then (scratchpad `dhcpdisc.py`: raw DISCOVER on `eno1` + the dongle, lists every OFFER). The EE hub had meanwhile given `.114` to a Ring Stick Up Cam (`9c:76:13:12:29:b6`), so two devices shared the address. Fix: `reolink_aio` `Host(...).reboot()`; it came back on its reserved `.38` after 40 s, and the Reolink entry was reconfigured to `.38` (snapshot 200). If a camera ever shows gateway `.1`, look for a second router on the LAN. Earlier the same day: after Zero re-set it up it came back at `.114` (MAC `74:24:ca:a5:ef:d6`), so the Reolink entry "Garage" failed on `.38` from 10:44. Fix: find it by port 9000 + MAC (`nmap -sn`, then `ip neigh`), then reconfigure the Reolink entry over REST (`POST /api/config/config_entries/flow` `{"handler":"reolink","entry_id":…,"source":"reconfigure"}`, then host/username/password). The first try said `cannot_connect` while the camera was busy; the second gave `reconfigure_successful`. Proven: entry loaded, `camera.garage_fluent` idle, snapshot 200. Camera cards on `bedroom-dash`, `kitchen-dash`, `lounge-dash`, `office-dash` and `wall-panel` now show the Reolink cameras (Garden → `camera.garden_flood_light`, Backdoor → `camera.backdoor`, Path → `camera.side_path`; `camera_view: auto`, no Ring-app tap), and the Ring Garden/Path/Backdoor motion, siren, volume and battery tiles are gone from `wall-panel`. Backups of each dashboard: scratchpad `lovelace-bak/<dash>-ringoff.json` (not kept). The B330s are also in HA's Reolink integration (entries Back door / Side Path / Driveway, snapshot cameras disabled by the integration); that integration wakes battery cameras on a timer. E1 Pros: RTSP/RTMP/ONVIF switched on from Elysium (`set_net_port`), added to the Reolink integration directly (entries Garage `.38`, Summer House `.49`) → `camera.garage_fluent`, `camera.summer_house_fluent`, snapshots 200. Not tested yet: motion-triggered recording and battery drain.
**Garden Flood Light (27 Nov 2026, Zero added it to Wi-Fi + the Reolink app):** `.58`, MAC `ec:71:db:e3:93:de`, UID `9527000MN5DG1Q24`, firmware v3.0.0.6133. HA found it (Reolink discovery) → entry "Garden Flood Light" `01M8EHHK7E4M3GHDWBHDJD3W3A`, area Back Garden; `camera.garden_flood_light_snapshots_fluent` enabled + hidden. Neolink camera `garden` → Generic entry "Garden Flood Light (Neolink)" `01M8EJ7HHYCMS2H8NVE8GZVXC4` = `camera.garden_flood_light` (same still URL template and `/garden/sub` as the B330s). **It needs two settings the B330s don't:** `stream = "subStream"` (with "both" its channel fills: "Reaching limit of channel") and `idle_disconnect = false`. With `idle_disconnect = true` every second open failed with RTSP 5XX while Neolink reconnected (tested: ok, fail, ok, 8 s views 30 s apart). With false: 4 of 4 opens worked, a 60 s view held, HA HLS live in 4 s, snapshot 200. Battery effect of staying connected: not measured yet; watch `sensor.garden_flood_light_battery` (81 % on 27 Nov 2026). **Battery drain fixed (27 Nov 2026 22:2x, Zero: "draining too quickly"):** with `idle_disconnect = false` it never slept: 99 % at 15:30 → 39 % at 22:15 (about 10 %/h; the B330s lost 1–3 %/h). Now `idle_disconnect = true` like the B330s (backup `neolink.toml.bak-20261127-garden`); with `[cameras.pause] on_client = true` in place the old 5XX is gone: 4 of 4 opens 30 s apart worked, snapshot 200. Work mode changed `detection_priority` → `power_saving` (`select.garden_flood_light_work_mode_battery`). `binary_sensor.garden_flood_light_sleep_status` is NOT live (last change was the HA restart), so judge it by the battery trend.
**E1 Pro power (Reolink DC-port spec, given 25 Nov 2026):** 5 V 1 A. Barrel socket = 2.5 mm plug, 0.7 mm pin, 9 mm long. Ours have the round barrel socket (Zero, 27 Nov 2026). The supply is a plug-in block with a fixed lead; its symbol reads − to + (Zero) = centre positive. To run them off the old Ring USB-C leads: Mcbazel USB-C female to 5V DC (2.5×0.7 tip, locked 5V 1A, centre positive). Avoid any "PD trigger/emulator" lead: those ask for 9–20 V.
**Not checked:** Wi-Fi signal at each outdoor spot; the doorbell's chime without a hub; record-on-motion and battery drain through Neolink.

## 3. Rules and decisions

| Rule | Why | Decided |
|---|---|---|
| Module mode follows one question: would cutting power break the fitting? No → **Edge**. Yes, with a wall switch → **Detach**. Yes, no wall switch → **Always On** (no module). | Edge kills a smart fan's Wi-Fi. Detach on a dumb light leaves it uncontrollable from the wall when the server is down. | Install page |
| Lounge and Master Bedroom fan modules stay **Detach** and stay ON (`fan_modules_always_on`). | Detach keeps mains on the smart fan. Edge would cut its power. | 9 Oct 2026 |
| Bedroom 2 and 3 fan modules are **plain power**, not Detach. Never add them to the Detach automations. | Zero: the boys use the fans' remotes. The wall switch is plain power. | 4 Nov 2026 |
| Leave modules on factory settings at the wall. Edge/Detach is set in software from HA/Z2M. | Nothing to do on site. | Install page |
| Never neutral or earth on S1/S2. No touch switches on S1/S2. The module goes wherever the neutral is (rose if the switch box has none). | Damages the module; a signal pair can't power a touch switch. | Install page |
| TV sockets (Lounge Philips + stick, Hisense + PS5, bedroom) are permanent live, never on a module. | The stick and the PS5 must stay on the network to turn the TV on. | Install page |
| Tablet sockets cut at 80 % and back on at 40 %. | A tablet held at 100 % swells its battery. | Aug 2026 |
| Smoke/CO alarms never depend on HA. HA only adds a phone/tablet warning on top. | Safety layer works with power, server and network down. | Install page |
| No camera on any tablet: `disableCamera=true`, camera motion detection off, HA `camera.<tablet>` disabled. Wake by touch or a Zigbee presence sensor. | Zero: "creepy". Tablets go in the children's bedrooms. Never re-enable. | 29 Oct 2026 |
| Say **Tuya app**, never Smart Life. | Zero has no Smart Life. | 29 Oct 2026 |
| Links handed to Zero on his PC: `https://homeassistant.cognitocoding.com`. Fire tablets and other LAN devices: `http://192.168.1.146:8123`. Away from home: `http://100.100.73.45:8123`. | Only Elysium, cosmos-hq and the cosmos laptop use Pi-hole. Never suggest changing the router's DHCP DNS. | 19 Aug 2026 |
| HA `internal_url` stays `http://192.168.1.146:8123`. | Voice PE fetches TTS from it. The hostname silently killed bedroom speech. | 19 Aug 2026 |
| It is a lived-in house: no "while the floors are up", no first-fix cable runs. Prefer wireless or plug-in. | No floors are up. Zero has corrected this more than once. | 9 Oct 2026 |
| Say "the house" / home. Never "the new house" or "after the move". | He lives there. | 7 Oct 2026 |
| Summer house stays a summer house: plug-in heater, battery lights, no fan, no module. | Zero's call. | 27 Oct 2026 |
| Summer House heater (Devola Intelligent, `.120` since 28 Nov 2026 (was `.123`; not reserved on the EE hub), id `bf21f1d94da3285920w4oc`) runs on **tuya_local** (27 Nov 2026, Zero): profile `devola_intelligent_heater`, protocol 3.5, `climate.summer_house_heater` (read: heat, 6 °C, target 5, preset `af` = anti-frost). Cloud device disabled; nothing referenced the old `climate.devola_intelligent_heater_2`. | Same recipe as the litter box (section on Tuya). | 27 Nov 2026 |
| There is no Office room. The office is Zero's desk in the Lounge. HA keeps an "Office" area on the Downstairs floor for `office-dash` and the Office tablet. | Zero's call. | 29 Oct 2026 |
| No Hue anywhere. No `emulated_hue`. | Zero rejects anything Hue-named. Alexa reaches Tuya through the Tuya app's Alexa skill. | 8 Oct and 25 Oct 2026 |
| Garage up-and-over uses a contact sensor, not a tilt sensor. Gate and up-and-over use the older 04P, not the PR2. | Tilt reports seconds late. The PR2 misses the first action after hours idle. | Install page |
| Presence is radar (06P), mains USB-C, within a lead of a socket. | PIR loses people sitting still. | Install page |
| Fans use two temperatures (on above, off below). | One figure makes the fan chatter on and off. | Aug 2026 |
| Bedroom presence lights are off-only; never switch on by themselves. | A self-switching light gets its sensor unplugged in week one. | Aug 2026 |
| Living Room dusk lamp triggers only on the way down. Off comes from the room emptying. One go per sitting. | Otherwise it lights the room and turns itself off. | Aug 2026 |
| The install page has ONE copy (this repo, GitHub Pages). No LAN IPs, `/dev/tty*` or `homeassistant.cognitocoding.com` on it. Update its Done list whenever something pairs. | Tony reads it, and a stale duplicate nearly overwrote it. | 18 Aug 2026 |
| Never relay a pairing PIN (VIDAA etc.) through chat. Zero types it in the HA UI. | PIN lasts 15 s. | 24 Oct 2026 |
| Never turn ADB off on the Fire Sticks or drop HA from them. | Zero bought them for HA control. | 24 Oct 2026 |
| Voice PE configs: never add `api: encryption:`. | Bricks the HA connection. | 17 Aug 2026 |
| Cat names: **Marshmellow** in HA (Tractive spells it Marshmallow; leave that). Sox lives at the house (Kitchen flap). Marshmellow stays at 28 Courageous. | — | 26 Sep 2026 |
| Lounge dashboard shows only the lounge light and fan, never other rooms' lights. | Zero's request. | 9 Oct 2026 |
| Apolosign: leave Fully `kioskMode` OFF unless Zero says otherwise. | Kiosk lock knocked it off Wi-Fi and locked him out of settings. | 6 Oct 2026 |
| Boiler: Potterton combi, run by the Optimum wall thermostat and its own RF receiver at the boiler. The thermostat's program is what fires the boiler. No HA or Tuya link to the receiver, and none is needed. The hall valve runs the same program. Settled 16 Nov 2026: don't suggest a new thermostat, Hive, a Sonoff thermostat or a ZBMINI on the boiler. | Zero's call. | 16 Nov 2026 |

---

## 4. Automations (`automations.yaml`, 4 Nov 2026)

| id | What it does | Why |
|---|---|---|
| ~~`front_door_motion_show_cameras`~~ | Removed with the 28 Courageous retirement (28 Nov 2026); its leftover `unavailable` entity removed from the registry the same evening. | — |
| `stairs_light_doorbell_after_dark` | Doorbell after sunset → bottom stairs light on 3 min, unless it was already on. Trigger: the Reolink D340B press (`binary_sensor.front_door_visitor` off → on; a press shows as on for ~5 s, seen 28 Nov 17:37:32). The Ring ding / last-activity triggers were removed when the Ring doorbell was disabled (29 Nov 2026, backup `automations.yaml.bak-20261129-ringbelloff`). Backup `automations.yaml.bak-20261129-reolinkbell`. Not yet seen firing after dark on a real press. | Ring push can fail. The poll is a 1–2 min fallback. |
| `lounge_fan_warm_occupied` | Blueprint: Lounge fan at 50 % when occupied and > 22 °C. Stops < 20.5 °C or 5 min empty. | Two thresholds stop chatter. |
| `lounge_empty_tv_light_off` | Lounge empty 10 min (+5 min sensor hold) → fan light off; if the stick is awake, TV Standby + stick sleep. Skips while the stick plays media (ADB `dumpsys audio`). Rechecks every 5 min. | The radar lost Zero sitting still and killed the TV mid-watch (10 Oct 2026). The androidtv state reads `idle` during playback, so never use it. |
| `wall_switch_fan_lights` | MQTT `toggle` from `Lounge Fan Module` / `Master Bedroom Fan Module` → toggles that fan's light. | Detach rockers only report a press. Bedroom 2/3 removed 4 Nov 2026. |
| `lounge_tablet_charge_limit` | Blueprint: `switch.lounge_tablet_socket` off at 80 %, on at 40 %. | Battery health. |
| `bedrooms_empty_light_off` | Bedroom 2 and Master Bedroom light off after 15 min empty, including after HA start (power cut). Master Bedroom proven 28 Nov 2026: light on 20:18:31 with the room empty since 18:04, automation turned it off 20:33:31. | Off-only rule. A power cut turns fans/lights on (power-on `on`). |
| `kitchen_empty_lights_off` | Kitchen 1 + Kitchen 2 off after Kitchen Presence has been clear 5 min (+5 min sensor hold = 10 min empty). Rechecks every 5 min. **Safeguards (Zero, 28 Nov 2026, after it switched off on him at 22:55):** never while a kitchen light has been on less than 15 min (template on `last_changed` via `expand()`), never while `binary_sensor.back_door_sensor_contact` is on (open). Sensor raised to `occupancy_sensitivity: high` (same as the Lounge) the same night: on `medium` it stayed `off` from 20:12 with Zero in the kitchen at 21:17 and 22:51. Proven 28 Nov 2026: sensor off 20:12:10, Kitchen 1 off 20:17:10. | Zero, 28 Nov 2026: "where no presence is sensed the lights are switched off". There was no such automation before. The sensor had also been stuck on "occupied" since 26 Nov 15:35 with `occupancy_timeout`/`occupancy_sensitivity` reading null; fixed with Z2M `device/configure` + set `{"occupancy_timeout":300,"occupancy_sensitivity":"medium"}`, and it cleared 5 min later. |
| `master_bedroom_empty_tv_off` | Master Bedroom Presence clear 15 min → the JVC Fire TV (`media_player.bedroom_jvc_fire_tv`, `.221`) and the Bedroom Fire Stick 4K (`.250`) each sent to sleep over ADB (`input keyevent 223`) if awake. Skips while either plays media (ADB `dumpsys audio`, as in the lounge); on the TV's HDMI input (`PassthroughPlayerActivity`) the TV always counts as playing, so there only the stick's check counts. Rechecks every 5 min. Proven 28 Nov 2026: stick 20:45:00 → off 20:45:10; TV woken 20:52, automation 21:05:00 → TV off 21:05:10 (`mWakefulness=Asleep`). The light is `bedrooms_empty_light_off`. | Zero, 28 Nov 2026: "turn the TV and light off if I'm not in there and have left them on". The bedroom TV is a **JVC Fire TV** (Zero, 28 Nov 2026; AFTSO001, `.221`). HA had it as `media_player.lounge_fire_tv` in the Living Room; renamed to `media_player.bedroom_jvc_fire_tv` / `remote.bedroom_jvc_fire_tv`, device "Bedroom JVC Fire TV", area Bedroom. The stick sleeping does not turn the TV off over CEC (keyevents 223, 177 and 26 tested, no `<Standby>` sent), so the TV is sent to sleep itself. ADB HOME on the stick turns the TV on (CEC `<Text View On>`). The DLNA "Bedroom TV" at `.244` is a Hisense VIDAA, not this TV. |
| `upstairs_hall_light_sun` | `light.stairs_top_light` on 30 min before sunset, off 30 min after sunrise. | Stands in for the planned presence lights (sensors not placed). |
| `playstation_tv_follows_ps5` | PS5 on → Hisense on via `vidaa_tv`, then HDMI2 (retries once). | CEC is dead on this Hisense. |
| `playstation_tv_off_with_ps5` | PS5 on → off → TV off, only if the TV is on HDMI2. | Don't kill the TV when it's on something else. |
| `smoke_co_alarm_phone_alert` | `Smoke Alarm Relay` toggle → `input_boolean.smoke_alarm_sounding` (red banner on first views), urgent ntfy, HA app push, screen on + overlay + TTS on Lounge, Apolosign, Bedroom and Office tablets. Clears after 15 min. | Alarm reaches the phone. Tested with the real alarms 29 Oct 2026. The **Hall tablet `.122` is not in it** (open). |
| `fan_modules_always_on` | `switch.lounge_fan_module` or `switch.master_bedroom_fan_module` off for 2 s, or HA start → turn both back on. | A Detach module must never cut a smart fan's power. Bedroom 2/3 removed 4 Nov 2026. |
| `kitchen_radiator_back_door` / `hall_radiator_front_door` | Door open → save the setpoint in `input_number.kitchen_radiator_saved_setpoint` / `input_number.hall_radiator_saved_setpoint` (never saves 5) → valve to 5 °C. Door shut 10 s, HA start, or every 10 min: door shut and valve still on 5 °C → put the saved setpoint back. | Don't heat the street. Until 18 Nov 2026 it used a `scene.create` snapshot, which stuck the kitchen on 5 °C twice that day: a 1 s close→open flicker snapshotted the 5, and an HA restart with the door open lost the snapshot (door came back `unknown→off`, not `on→off`). Tested 18 Nov: kitchen set to 5 °C with the door shut, back to 18.5 °C at the next 10-min tick. Backup `automations.yaml.bak-20261118-doors`. |
| `hall_ / kitchen_ / living_room_ / master_bedroom_ / bedroom_3_radiator_external_sensor` | Writes the room sensor into the valve's external temperature input on change, every 30 min and at HA start. | The valve heats to the room, not to the radiator. It also puts `select.*_radiator_temperature_sensor_select` back to `external` if it isn't. Until 27 Nov 2026 all five valves sat on `internal`, so the feed was ignored: the hall valve read 18.5 °C at its head with the room at 14.9, shut early, and the Optimum wall thermostat kept the boiler on (Zero saw ~3 °C between them). Fixed by switching to `external`, not by raising the schedule. Backup `automations.yaml.bak-20261127-sensorselect`. |
| `lounge_radiator_daytime` / `lounge_radiator_night` | 10:00 → 18 °C, 22:00 → 16 °C. | Zero's schedule. |
| `master_bedroom_radiator_schedule` | 06:00 → 18 °C (was 20: too hot once the valve heated to the room sensor, Zero 28 Nov 2026), 09:00 → 14 °C. | He sleeps cold. |
| `kitchen_radiator_schedule` | 06:00 → 17 °C, 22:00 → 14 °C. | Zero's schedule. |
| `hall_radiator_schedule` | 05:15 → 19.5, 09:30 → 18, 16:30 → 19, 22:30 → 14 °C. Front door open → only `input_number.hall_radiator_saved_setpoint` changes; the front-door rule puts it back. | Same program as the Optimum wall thermostat (27 Nov 2026). |
| Valves' own weekly schedules (`text.*_radiator_weekly_schedule_*`) | Ignored: every valve is in `heat`, not `auto`. Kitchen/Lounge/Bedroom/Bedroom 3 still hold factory times. | The HA automations above are the schedules. |
| `ring_push_watchdog` | Log "Shutting down push receiver" → reload the Ring entry after 2 min. | firebase_messaging gives up after 3 network errors. Needs `system_log: fire_event: true`, which is in config and loaded since HA started 16:22 on 4 Nov 2026. Not triggered yet. |

**Blueprints** in `config/blueprints/automation/zero/`:
- `fan_when_warm_and_occupied`: used by the Lounge only.
- `tablet_charge_limit`: used by the Lounge only.
- `cat_flap_log`: not used. Watches the room inside a flap, because no flap can tell which way a cat went. Default timeout 15 min: a sleeping cat barely moves.
- The HA built-in `motion_light` was meant for the Garage, 600 s. Not used.

**On the install page but not built (4 Nov 2026):**
- Master Bedroom fan on temperature.
- Bedroom 2/3 fans on temperature.
- Garage presence light.
- Garage heater dew-point control.
- Cat flap log.
- Hall/landing presence lights.
- Living Room dusk lamp.
- Office tablet charge limit.
- Washing machine done.
- Fridge/freezer 30-min alerts.

**Scripts:** `fire_tv_open_app` (WAKEUP + HOME, wait, launch, re-launch if not focused), `pstv_with_vpn`, Netflix/iPlayer per room, `play_music` / `stop_music`.

---


## 5. Dashboards and tablets

| Tablet | IP | Start URL | Charging |
|---|---|---|---|
| Lounge ("Fire Tablet") | `.163` | `http://192.168.1.146:8123/lounge-dash/lounge` | Lounge Tablet Socket 80/40. 22 Nov 2026: socket ON (Z2M `state: ON`) yet `sensor.lounge_ft_battery_state` went to discharging at 19:17 at 48 %, and the tablet ran flat about 22:30. Socket power-cycled from HA 23 Nov 07:02; tablet still not answering ping at 07:07; a socket that reads ON while the tablet discharges = the plug, lead or tablet end, not the automation. |
| Master Bedroom | `.247` | `.../bedroom-dash/bedroom` | Bed USB |
| Office (Zero's desk, Lounge) | `.190` | `.../office-dash/office` | Official Raspberry Pi USB-C supply (5 Nov 2026). Never an extension-lead USB port or the PC's USB: both gave too little power and it drained while "plugged in" (5 Nov: 8→5 % in 20 min). |
| Hall | `.122` | `.../hall-dash/hall` | Unverified |
| Kitchen Apolosign 21.5" | `.40` | `.../kitchen-dash/kitchen?kiosk` | Mains |
| Summer House | `.176` (reserved 9 Nov 2026) | `.../summer-house-dash/summer-house` | Unverified. Set up 9 Nov 2026: checklist settings applied and read back, HA entry "Summer House Tablet" (`*_fire_tablet_*_3`, camera disabled, area Summer House), in the smoke alert. **Fully Plus not licensed yet** (watermark; kiosk still locks, `kioskLocked` true after HA login). Restoring Fire OS from another tablet's backup does not carry Fully settings or the HA login over. 20–22 Nov 2026: `binary_sensor.fire_tablet_plugged_in_3` on, yet the battery fell 28 → 15 % in two days (about 1 % every 4 h), so its supply is too weak, same as the Office tablet on 5 Nov. Ran flat 24 Nov 2026 04:18 (`sensor.fire_tablet_battery_3` 0 → unavailable); 26 Nov `.176` no ping, HA entry `setup_retry`. Fix = the same as the Office: official Raspberry Pi USB-C supply. **28 Nov 2026: back on a proper charger (Zero).** `.176` pings, HA entry reloaded → loaded, battery 100 %, plugged in, kiosk locked, on `summer-house-dash`. If the battery still falls while plugged in, the charger isn't enough. |
| Bedroom 2, Bedroom 3 | — | On order | — |
| Garage | — | To buy | — |

`wall-panel` (Main DashBoard), `tv-remotes` and `map` are not on any tablet's start URL.

**What each dashboard must and must not show (Zero's rules)**
- Rooms are separate **dashboards, not tabs** inside one. Built wrong once, 18 Aug 2026.
- `lounge-dash`: lounge light and fan only (never other rooms' lights), TV/stick, PlayStation section, thermostat. The pet cam was removed from the Lounge (18 Aug and 31 Oct 2026); do not put it back. The Garage cam is in its cameras subview.
- `office-dash`: title "Office", lounge light + fan, diary, front/back/garden cameras, lounge temp/humidity/presence, thermostat. **Never the TV or PS5.**
- `bedroom-2-dash` / `bedroom-3-dash`: **deleted 4 Nov 2026 (Zero: "scrap them").** No tablet pointed at them. Backups of the storage files are in `~/lovelace.bedroom_[23]_dash.bak-20261104`. Do not recreate them.
- `summer-house-dash` (9 Nov 2026): Front door (doorbell camera → Ring app, front door contact, last ring), Summer house (temperature, humidity, door. **No summer house camera** (Zero: not needed when he is in there, 9 Nov 2026), hourly weather. Smoke banner in the header. Built so Zero can watch the front door from the summer house.
- **Heating → Schedule card (27 Nov 2026, Zero):** under the thermostat on `hall-dash`, `kitchen-dash`, `lounge-dash`, `office-dash` (Lounge) and `bedroom-dash`: a markdown card with that room's times and °C, the current slot in bold with "◀ now". The times are written in the card: when a schedule automation changes, change its card too (script pattern: lovelace/config → insert after the thermostat → lovelace/config/save).
- `hall-dash`: doorbell camera, front door contact, doorbell battery, Hall + Top of Stairs lights, hall thermostat, "Before you go" (back door, back gate, garage door, garage back door, summer house, Sox, Marshmellow), hourly weather.
- `kitchen-dash`: family calendar, weather, date/time, shopping list, Kitchen 1/2, radiator, Front Door camera, Cats badge → `/kitchen-dash/cats` (map + per-cat tiles + "Kitchen flap last used"). Install and Half Term badges were removed 3 Nov 2026.
- Main views show the house door `camera.front_door_live_view_2`. The 28 door stays in each `cameras-28` subview.
- **Live video does not play on the Fire tablets (tested on Office `.190`, 29 Nov 2026, WebView Chrome 138):** a camera card's live dialog shows one frame at 0:00, goes blank, and about 15 s later the page reloads to the dashboard (Zero: "it just opens up HA again"). Same for every camera, including the Garage E1 Pro, which plays in desktop Chrome. go2rtc MSE on the tablet: black at 0:00. Fully `playVideo` with Neolink RTSP: connected, read no frames. Separately, Neolink often refuses the first open while a battery camera wakes (`Invalid data found when processing input`; HA front door 12:18 and 12:22). Not fixed yet.
- Camera cards use `camera_view: auto`, not live. Five live streams eat bandwidth. Live doorbell video also crashes the Fire WebView (Chrome 104). The `cameras` subviews on kitchen, lounge and wall-panel still have `live` on Front Door and Garden (unverified whether they crash).
- Every Ring camera card on `lounge-dash`, `office-dash` and `hall-dash` taps to `intent:#Intent;package=com.ringapp.fire;end` (all cameras, not just the doorbell: Zero, 4 Nov 2026). Other dashboards: doorbell card only; `wall-panel` doorbell cards have no intent tap. The tap opens the Ring app, not live video in the browser.
- The red smoke banner (`input_boolean.smoke_alarm_sounding`) sits at the top of the first view of kitchen, lounge, bedroom, office and wall-panel.
- Calendar cards: only `dayGridMonth`, `dayGridDay`, `listWeek` exist. There is no week grid.
- A bare `switch.` shows under no Lights. Wrap module switches with switch_as_x.

**Fully Kiosk settings that matter** (all five read 4 Nov 2026; Fully Plus licensed on all)

| Setting | Value | Note |
|---|---|---|
| `kioskMode` | true (Apolosign false) | Off = drops out of kiosk. Only takes effect after `restartApp`. `deviceInfo.kioskLocked` is the honest read. |
| `microphoneAccess` | true | Off = the mic prompt every time. |
| `kioskExitGesture` | 0 (swipe from left) | Never try 3; it left Zero locked in. Don't guess values. PIN is factory 1234. |
| `disableCamera` | true | All five true (Apolosign fixed 4 Nov 2026). |
| `motionDetection`, `webcamAccess`, `motionDetectionAcoustic` | false | Camera rule. |
| `kioskAppWhitelist` | `com.ringapp.fire` | The Ring app on Fire is `com.ringapp.fire`, not `com.ringapp`. Ring is installed on the Office, Lounge and Hall tablets (4 Nov 2026). The Hall tablet's App Store said "network unreachable"; it was installed from amazon.co.uk → Deliver to the tablet instead. |
| `enableUrlOtherApps` | true | Needed for the intent tap. |
| `enablePopups` | true | HA opens url actions as a new window. Off = "popups and new tabs disabled". |
| `injectJsCode` | Office only: forces HA light theme | HA theme is per browser. Use the same on any tablet that flips dark. |
| `timeToScreensaverV2` | 300 (Apolosign 0) | — |

- Do not send `restartApp` while another app (Ring) is in front. On `.190` it left port 2323 closed until Zero reopened Fully by hand (4 Nov 2026).
- The Apolosign's kiosk layout comes from `?kiosk` on its URL, not the dashboard's `kiosk_mode`. Any URL pushed to it must keep `?kiosk`.
- Other dashboards use `kiosk_mode.mobile_settings`: hide sidebar and header below 1000 px.
- New tablet setup: copy settings by diffing `listSettings` off an existing tablet; camera settings go first. Fire setup forces Amazon Kids; tap Back about 5 times quickly to get past it. Reserve its IP on the EE hub.

---

## 6. Integrations and gotchas

- **Garage Presence 06P would not stay paired (26 Nov 2026), handed to Main Claude.** Two new SNZB-06P (`0x18690afffe169a2d`, `0x8c73dafffef60445`) each joined, interviewed, "Successfully configured" and then "left the network" 4–7 s later (11:08:54→11:09:01, 11:09:38→11:09:44), on a USB plug adapter as well as on Elysium's USB. After that, replug and a 5 s button hold gave no join attempt at all (debug log, no tcDeviceInd). Not yet looked at: why it leaves. Candidates: Z2M 2.13.0 (image 8 Oct 2026) vs the coordinator's Z-Stack 20210708 firmware. Both IEEEs sit in `configuration.yaml` with hex friendly names. permit_join closed, log level back to info. Also: a 06P needs 5 V 1 A; don't power it from a PC USB port.
- **Zigbee2MQTT pairing.**
  - Open `permit_join` over MQTT. For long windows, re-publish `{"time":254}` every 4 min.
  - ZBMINI with no installer: Zero flips the lighting breaker off for 10 s and back on; the module pairs on power-up. Don't tell him to press the module.
  - 06P: unplug and replug its USB.
  - **New 06Ps (26 Nov 2026, IEEE `18690a…`/`8c73da…`) paired then left 3–4 s later when join was open to all routers.** Fix: open join on the coordinator only (`{"time":254,"device":"0x00124b0039dfb9cc"}` to `zigbee2mqtt/bridge/request/permit_join`) and hold the button past 5 s until the LED flashes slowly and keeps flashing (one flash = not in pairing mode). Don't run two sessions opening/closing join at once.
  - Close permit_join after. Name the device, set its area, and set detach/power-on per section 3.
  - The pairing date is HA device_registry `created_at`, not the Z2M last-seen time.
- **DJT11LM cat flap.** It will not take a sensitivity write on this network; don't retry. The template `binary_sensor.kitchen_cat_flap_used` = vibration AND strength ≥ 15. It has not yet caught a real Sox trip.
- **TRVZB.** Fitted only where a plumber has put in a valve body. Each valve runs on its room sensor (external mode). Keep Wi-Fi off 2.4 GHz channel 1.
- **Tuya.**
  - Cloud entry `tuya` is linked to Zero's Tuya app account. tuya_local runs the Lounge (`.213`), Master Bedroom (`.106`) and Bedroom 2 (`.110`) fans locally. On each, the cloud light entity is disabled and the night light stays on cloud.
  - Find fans with `tinytuya.deviceScan` inside the HA container; a 6668 port scan misses them.
  - Fan spinning but HA says off (Lounge, 22 Nov 2026): nothing in HA had turned it on, and the fan's own chip reported DP 107 (motor) = False. Check it with `tinytuya.Device(id, host, local_key, version=3.4).status()` inside the HA container, using the key from `.storage/core.config_entries`. DP 101 is the key beep, not the fan. `fan.turn_on` then `fan.turn_off` does NOT fix it: the on sped the motor up and the off was ignored. What stopped it: the fan rebooted itself at 17:26 on 22 Nov. It was off the network for 39 s and came back with the motor off and the light on. No one touched the isolator, the Lounge Fan Module stayed on, and no Zigbee device dropped. The Kitchen Voice PE dropped off Wi-Fi a minute earlier, so a Wi-Fi blip is the likely trigger. Don't send HA commands to a fan in this state.
  - **Moving a Tuya device from cloud to tuya_local (recipe, 27 Nov 2026):** local key from the cloud entry's own login, read-only, inside the HA container: `tuya_sharing.Manager("HA_3y9q4ak7g4ephrvke", user_code, terminal_id, endpoint, token_info, listener)` from `.storage/core.config_entries` → `update_device_cache()` → `device_map[id].local_key`. Only while `token_info` is unexpired (`t + expire_time*1000` > now), so no refresh happens and HA's cloud token stays valid. Find the protocol with `tinytuya.Device(...).status()` trying 3.3/3.4/3.5. Then finish the discovered tuya_local flow over REST (`/api/config/config_entries/flow/<id>`: local step → select_type → name), disable the cloud device (`config/device_registry/update disabled_by user`), and move dashboard/automation references to the new entity ids.
  - A half-finished tuya_local flow blocks re-adding (`already_in_progress`, hidden). Only an HA restart clears it.
  - Changing a fan's IP: options flow. Options override data.
  - **A tuya_local device goes unavailable after a Wi-Fi blip = it took a new DHCP address (28 Nov 2026, daily run).** 01:05 the boosters dropped everyone (Elysium's dongle log: `DEAUTH_LEAVING` from the Garage booster); the Summer House heater came back at `.120`, not `.123`. Find it with `tinytuya.deviceScan(False,20)` in the HA container (match the device id), then the options flow over REST: `POST /api/config/config_entries/options/flow {"handler":<entry_id>}`, send back the form defaults with the new `host`. Back up `core.config_entries` first. Proven: `climate.summer_house_heater` heat, 9 °C, target 5, preset `af` 20 s later. Stop it recurring: reserve the address on the EE hub (section 1 recipe; not done unattended).
- **Alexa.** Lights and fans come through the Tuya app's Alexa skill. `alexa_devices` gives Nova speech out of the Echos.
  - HA restarts have broken `alexa_devices`. The fix is ⋮ → Reconfigure with password plus authenticator OTP (SMS not accepted). Restarts on 6 and 10 Oct 2026 did not break it.
  - The Bedroom light still needs renaming to "Bedroom Light" in the Alexa app.
- **Ring.**
  - The account has the house cameras plus the 28 cameras. The house doorbell is the `_2` set.
  - If dings stop but `last_activity` still updates, the push listener is dead. `custom_components/fcm_padding_fix` patches firebase-messaging 0.4.5 padding; remove it when upstream ships #37/#43. A dead listener after network blips is fixed by reloading the Ring entry (`ring_push_watchdog`).
  - Ring motion switches died on upstream bug core#178622 (3 Sep 2026). Unverified whether that bug is still present.
  - The doorbell drops off Wi-Fi when its battery is low.
  - (Gone since 28 Nov 2026: that camera is disabled.) `ha-health.sh` line "28 Marshmallow Battery" was the Ring **camera** at 28 Courageous, not Marshmellow's Tractive tracker (that one is `sensor.marshmellow_tracker_battery`, 95 % on 17 Nov 2026).
- Daily-run noise, not faults (16 Nov 2026): hundreds of `firebase_messaging ... Unexpected exception during read` a day while `event.*_motion` entities still update (push alive), and `Invalid value for number.*_radiator_timer_mode_target_temp: 0` from the TRVZBs. Since the 5129 valve firmware (first seen 22 Nov 2026 07:38) the TRVZBs also log `Invalid value for number.*_radiator_frost_protection_temperature: 0`, about 12 a day each; the HA entity keeps its real value (hall read 7 °C on 23 Nov), so it is noise too. Only act on Ring if motion/ding events stop.
- **Daily-run checks (20 Nov 2026).**
  - HA `/api/history/period/<start>` returns only ONE day after `<start>` unless you pass `end_time`. Without it, a 9-day query looks like events stopped.
  - "Zigbee device not seen in 24h": Z2M publishes no `last_seen` over MQTT and HA has no `*_last_seen` sensors. Read `lastSeen` (ms epoch) per device from `docker exec zigbee2mqtt cat /app/data/database.db` (one JSON per line, skip `type: Coordinator`); 26 Nov 2026: 38 devices, oldest 7.2 h. Z2M errors are in `/app/data/log/<latest>/log.log`, not just `docker logs`. `Garage Door` (04P) only checks in about every 36 h (13th 00:05 → 14th 12:03, 16th 00:02 → 17th 12:00). Up to about 40 h quiet is normal for it.
  - Unavailable but not faults (24 Nov 2026): 23 `alexa_devices` switches (`*_announcements`, `*_communications`, some `*_do_not_disturb`) carry `restored: true` = orphans the integration no longer provides, unavailable since the 21 Nov HA start while the entry is `loaded`. Never delete them unattended. `light.bedroom_3_light` / `_night_light` are unavailable whenever `switch.bedroom_3_fan_module` is off (plain power, so the fan has no mains).
  - **Battery-camera snapshot 500 (29 Nov 2026, daily run):** `camera_proxy/camera.side_path` and `camera.driveway` gave 500 because their Reolink snapshot cameras (`*_snapshots_fluent`) did, after a night of Baichuan UDP timeouts. Reloading the camera's Reolink entry (`POST /api/config/config_entries/entry/<id>/reload`) brought both back to 200 in 40 s. Test every Neolink camera's `camera_proxy` in the daily run, not just the log.
  - **Battery camera draining fast = something is holding it awake (30 Nov 2026, daily run).** Driveway 97 → 15 % overnight (about 6 %/h), Front Door 3 %/h, while Side Path / Backdoor lost under 1 %/h. Find who: `sudo timeout 20 tcpdump -ni eno1 -nn 'host <cam ip>'` (an asleep camera sends nothing; an awake one hundreds of packets), then `sudo ss -uanp | grep :<local port>` for the owner. Two causes found: (1) the **Office tablet left on `office-dash/cameras`**: its cards fetch a snapshot every 10 s, and once the Driveway was awake each fetch kept it awake (HA `python3` owned the session). Fix: Fully `loadStartUrl` on that tablet; Driveway went from ~1000 packets per 30 s to 1. Check every tablet's `currentPage` with `deviceInfo` in the daily run; a tablet on a `cameras` view is the suspect. (2) **Neolink holding the doorbell** (`neolink` owned the session, no RTSP client on 8564): `docker restart neolink` → it logs in to every camera once, then they go quiet (proven: no `.41` traffic a minute later). Snapshot 500 on `camera.driveway` the same morning: Reolink entry reload, as above.
  - Hall tablet `.122` pings but port 2323 refuses = Fully was killed (section 9). Short drops come back in a minute; one that lasts needs Fully opened by hand.
  - Ring motion pushes (`event.garden_motion`, `event.backdoor_motion`, `event.garage_motion`) stopped about 05:30 on 16 Nov 2026. Those cameras still record motion (`sensor.*_last_activity`, `category: motion`, several on 20 Nov), and the front doorbell still pushes motion and dings. Reloading the Ring entry (20 Nov 07:02) did not bring them back. No automation or script uses them (grep of `automations.yaml` / `scripts.yaml`). `switch.*_motion_detection` are unavailable (core#178622), so the motion setting can't be read from HA.
- **Lounge TV.**
  - ON = stick HOME (`input keyevent 3`) over CEC. A bare WAKEUP leaves the screen dark.
  - OFF = `remote.send_command Standby` on `remote.lounge_tv`. The Philips always reads "off" in HA (`/6/powerstate` 404).
  - Never remove either Fire entity. The old two-entity rule (built-in = power, stick = apps) came from the JVC. The Philips now takes the built-in's power role.
  - Philips Eco "Picture mute" blanks the screen; a volume key brings it back. Ambilight in standby is the TV's own setting, for Zero to turn off.
- **Philips lounge TV (`custom_components/philips_js`, 9 Nov 2026).** A copy of HA 2026.9.1's core integration with one patch in `coordinator.py`. The 55OLED760 has no `/powerstate` (404) and `/screenstate` always says "Off", so stock HA showed the TV off for good. The patch reads Chromecast port 8008 instead: open = on, closed = standby (both measured on the set 9 Nov). On an HA upgrade, re-copy core `philips_js` and re-apply the patch, or delete the folder if upstream fixes it.
- **PS5.**
  - `ps5-mqtt` handles rest and wake only. Launching a game is impossible via playactor by design; don't re-research it.
  - When running playactor by hand, add `NODE_OPTIONS=--require /app/ps5-mqtt/server/dist/playactor-preload.js`.
  - The local skip-Login patch must be re-applied if the image updates. The PSN npsso expires about 7 Dec 2026.
  - Hisense control uses the `vidaa_tv` custom component with a local HDMI2 patch in `coordinator.py`. Code changes need a full HA restart. The TV's MQTT port 36669 is a dead end.
- **Fire Sticks.** If an "Allow USB debugging" loop appears, unplug the stick for 30 s. `adb_allowed_connection_time` is 0. Never send Zero into Settings while a dialog blocks the screen.
- **Voice PE / Hey Nova.**
  - **Adding a NEW unit — do exactly this, nothing else (14 Nov 2026: I sent Zero to the phone app, then a website, then Bluetooth, before finding this):**
    1. Copy `esphome/config/home-assistant-voice-office.yaml` to `<room>-voice.yaml`, change `name` (≤31 chars) and `friendly_name`, compile in the `esphome` container.
    2. Zero plugs the unit into **Elysium's USB** with a USB-C cable. It shows as `/dev/ttyACM0`.
    3. Flash with a throwaway container that has `--device /dev/ttyACM0` (the `esphome` container has no device mapping). Wi-Fi is baked into the firmware, so no app, website or Bluetooth onboarding.
    4. He moves it to the room. HA discovers it on Wi-Fi → add it, set area, `select.*_wake_word` = Hey Nova, `select.*_assistant` = Nova, reserve the IP on the EE hub.
    - Never route a new unit through the HA app, the Voice PE website or HA Bluetooth: Elysium has no BlueZ, and that is not how any unit here was done.
  - Custom microWakeWord model served from `/local/wakeword/hey_nova.*`, cutoff 0.98.
  - If a speaker goes deaf, check `select.*_wake_word` = Hey Nova and `select.*_assistant` = Nova first.
  - After flashing, reload the esphome entry.
  - Voice "stops working": check `docker logs whisper` for empty transcripts before blaming Nova.
  - **Wake word fires but replies say "I only caught 'you'" or nothing (empty `stt-no-text-recognized`) → weak Wi-Fi, not the mic or Nova.** Read the unit's signal: `esphome logs` fails with "Connection requires encryption" because HA holds a `noise_psk` for every unit, so use `aioesphomeapi` inside the `homeassistant` container with the `noise_psk` from `core.config_entries` (`subscribe_logs(..., dump_config=True)` prints `Signal strength` and `BSSID`). Kitchen reads -42 dB and works. The Summer House unit read -75 dB on the EE hub's BSSID on 14 Nov 2026, logged `api.connection ... Socket operation failed errno=11`, and only one go out of several worked. 19 Nov 2026 (Garage booster live): still on the upstairs booster `6E:70:56:68:E5:5C`, channel 6, -74 dB, not the Garage booster. Its three requests that morning were all heard, no errors. Same day: `summer-house-voice.yaml` now lists the Garage booster BSSID `0A:F8:7E:37:5C:43` first (priority 10), with a plain SSID fallback (backup `.bak-20261119`). OTA from the esphome container: `docker exec esphome esphome compile summer-house-voice.yaml` then `docker exec esphome esphome upload summer-house-voice.yaml --device 192.168.1.72`. After: Garage booster, -66 dB, ping 3–18 ms (was 150–220 ms). Pipeline history: websocket `assist_pipeline/pipeline_debug/list` + `/get`.
  - **Kitchen Voice** (14 Nov 2026): second Kitchen unit, `kitchen-voice.yaml`, `.157`, MAC `20:f8:3b:09:ba:25`, -49 dB on the EE hub. Entities `*.kitchen_voice_*`, area Kitchen, Hey Nova / Nova, finished speaking `aggressive` like the others. A new ESPHome entry defaults that to `default`, so set it. Added over REST: `POST /api/config/config_entries/flow {"handler":"esphome"}` then `{"host":...,"port":6053}`. IP not yet reserved on the EE hub. The old Kitchen unit (`09c7c5`) is now Lounge Voice.
  - The Summer House unit sits on the old **Office Voice** HA entry (host `.72`), so its entities are `*.office_voice_*` with friendly names "Summer House Voice ...".
  - **Voice PE answers the TV and won't stop** (Bedroom, 21 Nov 2026): every reply re-opens the mic, Whisper hears the TV as a question. Stop it now: `switch.bedroom_voice_mute` on + `media_player.volume_set` 0 on its media player. Fix in `conversation.py` (backup `.bak-20261121`): Zero's sign-offs (`catch you later`, `see you later`, `goodnight`, `bye`…) anywhere in the sentence close the mic; a lone noise word (`you`) closes it; after 3 back-to-back follow-ups the mic closes until "Hey Nova". Pipeline history showed it: `assist_pipeline/pipeline_debug/list` + `/get`, `continue_conversation: true` on every TV transcript.
  - Editing `custom_components/nova/conversation.py` needs a full HA restart.
  - Live 4 Nov 2026: Kitchen is up. Bedroom (`.153`) and Office (`.198`) are unavailable. The 4th unit is not in HA.
- **Hue (historical).** No Hue in the house since 8 Oct 2026. If a bulb is ever needed: factory reset from the Hue Bluetooth app. Deleting it doesn't reset it, and touchlink is impossible here.
- **Cats / Tractive.** `device_tracker.sox`, `device_tracker.marshmellow`. Hardware QCGTANTA = Sox, VGDLXEGO = Marshmellow. Each tracker needs its own premium subscription. Battery `0` + `sensor.*_tracker_status` = `not_reporting` comes from Tractive's cloud: the tracker is flat or off. Reloading the tractive entry does not change it (tested 15 Nov 2026); it needs charging. The CARTO watermark on maps is HA core's.
- **hOn washing machine** (`custom_components/hon`): cloud only. Not in HA config entries on 4 Nov 2026 (unverified whether it was ever configured).
- **Hildebrand Glow:** installed via HACS. No config entry on 4 Nov 2026.
- **Printer:** Canon TS4100i via ipp at `.115`, reserved on the MR600 3 Nov 2026.
- **HA updates:** `docker compose pull homeassistant && docker compose up -d homeassistant` in `~/projects/homeassistant/`. Proxy settings live in `.storage/http`, not YAML.

---

## 7. Still open / waiting on hardware

| Item | Last true |
|---|---|
| 3 × Fire HD 8 on order (summer house, Bedroom 2, Bedroom 3). 1 × Fire HD 8 to buy (Garage). | 31 Oct 2026 |
| 2 × FULEN lights and a solar Ring camera to buy for the summer house. | 31 Oct 2026 |
| Ring → Reolink parts list (21 Nov 2026, not bought): 1 × Reolink Home Hub (8 cameras max, in the Garage by Elysium), 1 × Reolink Doorbell Battery (Front Door), 7 × Argus Eco with solar panel, current hardware only (about £70 each on Amazon UK, listing says "Home Hub Compatible"; Kitchen and Lounge without the panel). Reolink's hub list (support article 32379509281561) supports Argus Eco BIPC_561MIX16M82B1653MP / BIPC_566MIX16M82B1643MP / BIPC NT1BNO25MPW3B16V7; the old BIPC_36S3216MGUN is not supported. Zero found "Argus Eco B330 with solar panel" listings (21 Nov 2026): every B330 hardware version is supported (upgrade firmware first), and B330 shares the Argus 3 Pro's hardware numbers. Swapped from Argus 4 Pro on price (Zero: "4 times the price"). HA Reolink integration via the hub. No Frigate: battery cameras can't stream 24/7. | 21 Nov 2026 |
| **First E1 Pro live (25 Nov 2026):** linked in the Reolink app by Zero. It joined the house Wi-Fi on 5 GHz (EE hub row "E1 5 GHz") at `.38`, MAC `74:24:ca:a5:ef:d6`, reserved on the EE hub (Static, Always use this IP address: YES). The app ALSO put it on the Reolink hub as channel 0 (hardware IPC_NT1NA45MP = supported, firmware v3.1.0.4417_2412122130, `update.e1_pro_firmware` off = up to date). HA: Reolink integration added through the hub (config flow `host 192.168.1.128`, user `admin`, password from `secrets.yaml`), entry "Reolink Hub" loaded, entities `*.e1_pro_*` + `*.reolink_hub_*`, `camera.e1_pro_fluent`. Find a new Reolink on the LAN: ping sweep `.20–.253`, then the one with port 9000 open. | 25 Nov 2026 |
| **Home Hub Pro was the right hub and was missed (Zero, 25 Nov 2026):** 12 cameras on the £143 listing Zero found ("Reolink Home Hub Pro, All-in-one Centre, AES-128"), takes up to a 16TB hard drive (no microSD needed). Enough for all 9. Janus only quoted £309.99 (Reolink GB store) and never gave its camera count or storage. When comparing kit, compare capacity and storage, not just the listed price. | 25 Nov 2026 |
| **Hub swapped to the Home Hub Pro (Zero, 25 Nov 2026).** Bought: Home Hub Pro (12 cameras, one 3.5" HDD up to 16TB) + Seagate SkyHawk 4TB ST4000VX015 (on Reolink's tested list). All 9 cameras (3 B330, floodlight, doorbell, 4 E1 Pro) go on the Pro; clips save to its drive. **No microSD cards needed.** The old Home Hub (`ec:71:db:cb:0d:4c`) was cleared 25 Nov for Zero to sell: HA entry "Reolink Hub" deleted (0 entities left), factory reset via HTTP API `[{"cmd":"Restore","action":0,"param":{}}]` → `rspCode 200` (back in ~65 s; old password refused, `admin` + blank accepted, no cameras), EE hub reservation for `.128` set back to NO. The Reolink app account may still list it: remove it there before selling. | 25 Nov 2026 |
| **Both hubs going back (Zero, 27 Nov 2026).** The three B330s (hw BIPC_NT1BNO25MPW5C13V2) don't work with either hub. The old Home Hub (already reset) and the Home Hub Pro are returned, not sold. The SkyHawk 4TB stays and goes inside Elysium. Plan now: Neolink + free self-hosted recording on Elysium (camera table, section 2). | 27 Nov 2026 |
| **All ordered 21 Nov 2026, eBay (used / refurb / ex-demo), £450 total (Zero):** Reolink Home Hub; 3 × Argus Eco B330 + solar (Backdoor, Path, Drive); Solar Floodlight Cam (back Garden); D340B battery doorbell, white (Front Door; the Home Hub is its chime); 4 × E1 Pro / E330 (Garage, Summer House, Kitchen and Lounge pet cams, plug-in, HA direct). Hub load: 6 of 8. On arrival: factory-reset every unit, read its hardware version against support article 32379509281561 (E330: IPC_NT1NA45MP or IPC_566SD54MP), update firmware, reserve its IP on the EE hub, add the hub + each E1 Pro to HA's Reolink integration, move automations off `event.*_motion` / Ring entities. Ring gets sold afterwards (Zero wants to recoup the cost): only sell each Ring unit once its Reolink replacement is proven in HA, then cancel the Ring plan. **No cloud (Zero, 24 Nov 2026):** after setup and firmware updates, block internet for the Reolink hub and the E1 Pros (EE hub → Advanced settings → Access control, not checked yet). View from away through HA over Tailscale. No VLAN: the EE hub and boosters can't do it, so it waits for Zero's own router. Garage booster has one Ethernet port: Zero ordered an unmanaged switch (booster → switch → Elysium + Reolink hub). | 21 Nov 2026 |
| Presence sensors to place: hall, landing, Bedroom 3 (Garage done 26 Nov 2026). | 26 Nov 2026 |
| Plumber to fit TRV valve bodies. Bedroom 2 valve skipped (bed). 6th head not found. | 3 Nov 2026 |
| Friday 27 Nov 2026: new boiler fitted, and the plumber looks at the Bedroom 3 radiator (no flow). After: check the thermostat fires the new boiler and Bedroom 3 warms, then log the boiler model. | 24 Nov 2026 |
| Garage CHANFOK fan into the Tuya app (pairing failed 29 Oct). Garage module mode Edge vs the Detach rule — Zero to decide. | 4 Nov 2026 |
| ~~`climate.garage_heater` unavailable~~ done 27 Nov 2026 (`climate.garage_heater_2`, tuya_local). No dew-point automation. 27 Nov 2026: the Garage heater (id `bfcd9b736d1ef2e38fhubi`, Devola Intelligent, same product as the Summer House one) is offline in the Tuya cloud and not answering on the LAN; the `.119` HA discovered for it now belongs to a Ring camera (MAC `9c:76:13:11:2d:f0`). Zero, 27 Nov 2026: it is switched off at the wall while the boiler is being changed in the Garage. Its tuya_local move waits until it is switched back on: protocol 3.5 and profile `devola_intelligent_heater`, as on the Summer House one. | 4 Nov 2026 |
| Broadband: router goes in the Lounge. Then re-check `ping -c 30 192.168.1.213` and re-make the reservations. Elysium onto its wired point. | 3 Nov 2026 |
| Ring app installed only on the Office tablet; install `com.ringapp.fire` on the others. | 4 Nov 2026 |
| Office tablet still low while "plugged in" (11 % at 17:34). | 4 Nov 2026 |
| Bedroom and Office Voice PEs unavailable. Living Room Voice PE not in HA. | 4 Nov 2026 |
| Alexa: rename the bedroom light to "Bedroom Light" in the Alexa app. | 26 Oct 2026 |
| PS5 → TV automations not yet seen triggered by the controller. | 26 Oct 2026 |
| Lounge presence missed Zero sitting still once (24 Oct). Watch it. | 26 Oct 2026 |
| Marshmellow tracker battery 19 %. | 4 Nov 2026 |
| Still to come, not specced: smart meter (Glow), bathroom/kitchen extractor survey, room-level presence via ESP32 BLE proxies (try two first). | Install page |
| HA "Office" area still carries the alias "Summer House" while a separate Summer House area exists. | 4 Nov 2026 |

---

## 8. How to check before changing anything

All of these are reads. Never write config from the shell. `automations.yaml` is root-owned; changes go through the HA API.

```sh
# Token
T=$(docker exec nova printenv HA_TOKEN)

# All states / one entity
curl -s -H "Authorization: Bearer $T" http://192.168.1.146:8123/api/states | python3 -m json.tool | less
curl -s -H "Authorization: Bearer $T" http://192.168.1.146:8123/api/states/switch.lounge_fan_module_detach_relay_mode

# Module modes at a glance
curl -s -H "Authorization: Bearer $T" http://192.168.1.146:8123/api/states | python3 -c "import json,sys;[print(e['entity_id'],e['state']) for e in json.load(sys.stdin) if 'detach_relay_mode' in e['entity_id'] or e['entity_id'].endswith('power_on_behavior')]"

# One automation's config (writes: POST same path, then automation/reload)
curl -s -H "Authorization: Bearer $T" http://192.168.1.146:8123/api/config/automation/config/fan_modules_always_on

# Config files (root-owned)
sudo cat ~/projects/homeassistant/config/automations.yaml
sudo python3 -c "import json;[print(e['domain'],e['title'],e['data'].get('host'),e.get('options',{}).get('host')) for e in json.load(open('/home/coolzerohacks/projects/homeassistant/config/.storage/core.config_entries'))['data']['entries']]"
```

```sh
# Dashboards: websocket only (url_path uses hyphens; the .storage file uses underscores)
T=$(docker exec nova printenv HA_TOKEN) python3 -c "
import json,os,websocket
w=websocket.create_connection('ws://192.168.1.146:8123/api/websocket'); w.recv()
w.send(json.dumps({'type':'auth','access_token':os.environ['T']})); w.recv()
w.send(json.dumps({'id':1,'type':'lovelace/config','url_path':'hall-dash'})); print(json.dumps(json.loads(w.recv())['result'],indent=1))"
# Or read the file: sudo cat ~/projects/homeassistant/config/.storage/lovelace.hall_dash
# To SEE a dashboard: headless Chrome with localStorage.hassTokens (Fully screenshots miss WebGL/maps).
```

```sh
# Zigbee2MQTT config and device list (password comes from its own config; never print it)
docker exec zigbee2mqtt cat /app/data/configuration.yaml
P=$(docker exec zigbee2mqtt sh -c "grep -A4 '^mqtt:' /app/data/configuration.yaml | awk '/password:/{print \$2}'")
docker exec mosquitto mosquitto_sub -h localhost -u nova -P "$P" -t 'zigbee2mqtt/bridge/devices' -C 1 -W 5 | python3 -m json.tool | less
# Watch wall-switch presses live
docker exec mosquitto mosquitto_sub -h localhost -u nova -P "$P" -t 'zigbee2mqtt/+/action' -v
```

```sh
# Fully Kiosk (host + password per tablet live in core.config_entries, domain fully_kiosk)
curl -s -G "http://<host>:2323/" --data-urlencode cmd=deviceInfo   --data-urlencode type=json --data-urlencode "password=<pw>"
curl -s -G "http://<host>:2323/" --data-urlencode cmd=listSettings --data-urlencode type=json --data-urlencode "password=<pw>"
# The way out of kiosk that always works: http://<host>:2323 in a LAN browser.
```

```sh
# Elysium network
ip -br addr; ip route; journalctl -t wifi-watchdog --since today; journalctl -k --since -10min | grep mt7921u
```

Where secrets live: HA token in the `nova` container env (`Nova-2.0/.env`). MQTT password in Z2M `configuration.yaml`. Fully passwords in HA `core.config_entries`. Wi-Fi password in esphome `secrets.yaml`. Fully admin password also in the Pantheon vault (`FULLY_KIOSK_ADMIN_PASSWORD`); it is not the same on every tablet, so trust `core.config_entries`.

## 9. New tablet checklist (every Fire tablet; written 4 Nov 2026)

Set these on any new Fire tablet before calling it done. Values were read off live tablets. Set them through Fully's REST (`setBooleanSetting` / `setStringSetting`), then read them back with `listSettings`.

| Step / setting | Value | Why |
|---|---|---|
| Fire setup | Tap Back ~5 times fast to get past the forced Amazon Kids screen. | New Fire setup forces Amazon Kids even with no child profile. |
| Router reservation | Reserve its MAC on the EE hub (Address table → device → Always use this IP). | Tablets use the IP, not the hostname (no Pi-hole). |
| Fully Plus licence | Licensed | Popups, kiosk, regain focus and global orientation are Plus features. |
| HA integration | Add `fully_kiosk` with host + remote admin password | Password then lives in `core.config_entries`. |
| `startURL` | `http://192.168.1.146:8123/<room>-dash/<view>` | |
| `kioskMode` | true (Apolosign: false, see section 6) | Off = drops out of kiosk. Takes effect after `loadStartUrl` or `restartApp`. Check `deviceInfo.kioskLocked`. |
| `kioskExitGesture` / `disableKioskExitGesture` | `0` / false | Left-edge swipe + PIN 1234 is the way out on the tablet. Gesture 3 does not work. |
| `microphoneAccess` | true | Off = mic prompt every time. |
| `disableCamera` true; `motionDetection`, `webcamAccess`, `motionDetectionAcoustic` false; HA `camera.<tablet>` disabled | | No tablet cameras (Zero: "creepy"). |
| Ring app | Install from **amazon.co.uk → Apps & Games → Ring → Deliver to <tablet>** if the tablet's App Store says "network unreachable" (Hall, 4 Nov 2026). | Doorbell/camera cards open the Ring app; live video crashes the Fire WebView. |
| `kioskAppWhitelist` | `com.ringapp.fire` | Ring's package on Fire. `com.ringapp` does nothing. |
| `enableUrlOtherApps` | true | Lets the `intent:` link leave Fully. |
| `enablePopups` | true | HA opens url actions as a new window. Off = "popups and new tabs disabled". |
| `forceScreenOrientation` | `3` (Reverse Portrait: power lead at the bottom) | Zero's choice, 4 Nov 2026. Values from Fully's own page: 0 Auto, 1 Portrait, 2 Landscape, 3 Reverse Portrait, 4 Reverse Landscape. Not on the Apolosign (landscape wall screen). |
| `forceScreenOrientationGlobal` | true | Makes the Ring app follow the orientation (it locks itself upright otherwise). |
| `timeToRegainFocus` | `120` | Fully comes back to the front 2 min after the **last touch** (its idle clock is `lastUserInteractionTime`; touches in Ring restart it because `touchesOtherAppsBreakIdle=true`). Proven on the Lounge tablet 20:45 4 Nov 2026: flipped back at idle 126 s. It did not fire once earlier that evening, so a backup job runs on Elysium: `/usr/local/sbin/tablets-back-to-fully`, root crontab every minute, same rule (other app + 2 min since last touch → `toForeground`), logs to `journalctl -t tablets-back-to-fully`. It reads hosts from HA's fully_kiosk entries, so a new tablet is covered once it is in HA. |
| `touchesOtherAppsBreakIdle` | true | Touching Ring restarts the 2 minutes, so it isn't pulled away mid-use. |
| Dashboard cameras | Every Ring camera card: `tap_action: url` → `intent:#Intent;package=com.ringapp.fire;end`; `camera_view: auto`. | |
| Smoke alert | Add the tablet to `smoke_co_alarm_phone_alert` (screen on + overlay + TTS, and the overlay clear at the end). | Hall added 4 Nov 2026 as `*_fire_tablet_*_2`; summer house 9 Nov 2026 as `*_fire_tablet_*_3`. |

| `launchOnBoot` | true | Was false on all four Fire tablets until 4 Nov 2026, so Fully did not come back after a restart. |
| `keepScreenOn` + `keepScreenOnAdvanced` | true + true | The screen must never really switch off: idle = Fully screensaver (black), tap = dashboard. Every tablet has a Fire OS passcode, so a real screen-off lands on the Amazon passcode screen. Plain `keepScreenOn` only holds while Fully is in front; on 5 Nov 2026 the Office tablet had Ring open, Fire OS switched the screen off at 14:35 and it came back on the passcode. Advanced added to all four Fire tablets 5 Nov 2026. |

**Fire OS kills Fully (4 Nov 2026, proven from Fully's own log via remote admin `home?cmd=showLog`).** A kill shows as "Start app ..." with no "Exit app" before it; a crash shows "Restart app after Uncaught Crash" and Fully restarts itself. Kills seen: Office 16:03/16:05/16:26, Hall 19:50 (Ring open), Lounge ~20:51 (6 min after Ring was left in the background). After a kill the tablet sits on the Fire home screen because `com.amazon.firelauncher` is still the default launcher, and nothing relaunches Fully. The real fix is making Fully the launcher (`adb shell pm disable-user --user 0 com.amazon.firelauncher`), which needs Developer Options + Enable ADB + a USB cable to Elysium once per tablet (adb is installed on Elysium). Zero: "all too much", 4 Nov 2026 — not done. Don't push it again unless he raises it.

**Fully stops answering on port 2323 when another app (Ring) is in front on some tablets** (that is Fully being killed, see above). Don't send `restartApp` then: it can leave Fully closed until someone opens it by hand.
