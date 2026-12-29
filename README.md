# Home Assistant Notification LED

A small ESPHome-powered light that shows what Home Assistant wants from you, at a glance:

| Color / effect | Meaning |
|---|---|
| 🔴 Blinking red | Failed login attempt (or a banned IP) |
| 🟠 Breathing orange | A repair is waiting in **Settings → System → Repairs** |
| 🟡 Solid yellow | Any other notification in the bell |
| 🔵 Solid blue | An installable update is available |
| ⚫ Off | Nothing to do |

If several things are pending at once, the most important one wins, in the order above.

The 3D-printable case is on MakerWorld: **[https://makerworld.com/en/models/3954070-home-assistant-notification-led]**

---

## Parts

- ESP32-C3 SuperMini
- WS2812B ECO LED strip, 16 LEDs
- Thin wire (28 AWG is fine)
- USB-C cable and a USB power supply
- One M2.5x5 screw

## Wiring

| ESP32-C3 SuperMini | LED strip |
|---|---|
| 5V | 5V |
| GND | GND |
| GPIO3 | DIN |

Notes:
- **Connect the strip's DIN end**, not DOUT. The arrows on the strip must point away from the ESP.
- **Pins to avoid** on the C3 SuperMini: GPIO2, 8, 9 (strapping pins / onboard LED / BOOT button), GPIO18/19 (USB) and GPIO20/21 (UART).

---

## Step 1: Flash the ESP

1. In ESPHome (the Home Assistant app or the standalone dashboard), create a new device and paste in [`esphome/ha-notification-led.yaml`](esphome/ha-notification-led.yaml).
   Keep the `api:` encryption key that ESPHome generates for you.
2. Set up your `wifi_ssid` and `wifi_password` secrets.
3. Install it on the ESP over USB the first time; later updates can go over Wi-Fi.
4. Home Assistant will discover the device. Add it under **Settings → Devices & services**.

You should now have an entity called **`light.notification_led`**. Turn it on from the dashboard to check the wiring before going further.

> If Wi-Fi is unstable, uncomment `output_power: 8.5dB` in the config. Many C3 SuperMini boards have a poorly tuned antenna.

---

## Step 2: Create two helpers

Go to **Settings → Devices & services → Helpers → Create helper → Toggle** and create:

| Name | Entity ID |
|---|---|
| Notif Login | `input_boolean.notif_login` |
| Notif Generic | `input_boolean.notif_generic` |

> ⚠️ **Check the entity IDs.** If you type `input_boolean.notif_login` into the *Name* field, Home Assistant turns it into `input_boolean.input_boolean_notif_login` and nothing will work. After creating each helper, open its settings (⚙️) and make sure the **Entity ID** matches the table exactly.

---

## Step 3: Add the template sensor

This sensor works out which state the LED should show. Copy the contents of [`homeassistant/template_sensor.yaml`](homeassistant/template_sensor.yaml) into your `configuration.yaml`.

> If your `configuration.yaml` already has a `template:` line, don't add a second one. Put the `- triggers:` block under the existing `template:`, otherwise one of them silently replaces the other.

Then reload it: **Developer Tools → YAML → Template entities** (or restart Home Assistant).

You should now have **`sensor.notification_led_state`**, with one of these values: `login`, `repair`, `notification`, `update` or `none`.

What the sensor does:
- **Repairs:** counts repair issues, but skips ones you've chosen to **ignore**. (Ignored repairs are hidden in the UI but still exist in the background.)
- **Updates:** counts only updates Home Assistant can actually install. "Not installable" updates, like a Proxmox node shown by an integration, are skipped.
- It refreshes once a minute, because repairs and updates don't trigger it on their own.

---

## Step 4: Add the three automations

For each file below, go to **Settings → Automations & scenes → Create automation → Create new automation**, open the **⋮** menu (top right), choose **Edit in YAML**, replace everything with the file's contents, and save.

1. [`automation_track_notifications.yaml`](homeassistant/automation_track_notifications.yaml)
   Watches the notification bell. A failed-login notification (`http-login`) or an IP ban (`ip-ban`) switches on `notif_login`; anything else switches on `notif_generic`. Dismissing the notification switches the helper off again.

2. [`automation_reset_on_startup.yaml`](homeassistant/automation_reset_on_startup.yaml)
   Notifications don't survive a Home Assistant restart, so this resets both helpers at startup.

3. [`automation_apply_state.yaml`](homeassistant/automation_apply_state.yaml)
   Sets the LED's color and effect whenever the sensor changes, when Home Assistant starts, and when the ESP comes back online after a reboot or power cut.

   **Optional:** this file has a commented-out block that only updates the LED while you're at home. To use it, uncomment the `conditions:` block and the extra `person` trigger, and replace `person.your_name` with your own person entity.

After saving the last one, open it and click **⋮ → Run actions** once so the LED shows the current state straight away.

---

## Step 5: Test it

- **Notification (yellow):** in **Developer Tools → Actions**, run `persistent_notification.create` with any message. Dismiss it from the bell, and the LED should go back to the previous state.
- **Failed login (blinking red):** open Home Assistant in a private browser window and log in with a wrong password. Dismiss the "Login attempt failed" notification to clear it.
- **Update (blue):** shows automatically whenever an installable update is waiting.
- **Repair (orange):** shows when a real repair appears; you can't easily trigger one on purpose.

---

## Customizing

- **Colors and brightness:** change `rgb_color` and `brightness_pct` in `automation_apply_state.yaml`. WS2812 LEDs lean red at low brightness, so orange may need more green (for example `[255, 170, 0]`).
- **Blink speed:** change the two `duration` values of the `Strobe` effect in the ESPHome config.
- **Breathing speed:** change `transition_length` and `update_interval` of the `Pulse` effect (keep them equal for continuous breathing). `min_brightness` sets how far it fades.
- **Priority order:** reorder the `if` / `elif` lines in the template sensor.

---

## Troubleshooting

**The LED doesn't turn on at all.**
Turn it on manually from **Developer Tools → Actions** (`light.turn_on` on `light.notification_led`). If that doesn't work, it's the wiring: DIN vs DOUT, shared GND, the right GPIO, 5V at the strip, and the logic-level note above.

**The LED shows orange (repair) but the Repairs page is empty.**
You probably have an ignored repair, and the sensor is missing the filter. Check in **Developer Tools → Template**:
```jinja
{% for key, i in issues().items() %}
{{ key }} → {{ i }}
{% endfor %}
```
Issues with a `dismissed_version` are ignored ones; the sensor in this repo already skips them.

**The LED stays blue but there's nothing to install.**
It's a "not installable" update. The sensor in this repo skips them. Make sure you're using the latest `template_sensor.yaml` and have reloaded template entities.

**The sensor never changes to `login` or `notification`.**
Check the helper entity IDs (Step 2), and look at the automation traces under **Automations → Notif LED - track notifications → ⋮ → Traces**.

**Colors look wrong (for example red shows as green).**
Change `channel_colors: GRB` in the ESPHome config to match your strip (some use `RGB`).

---

## Files

```
esphome/
  ha-notification-led.yaml           ESPHome config for the ESP32-C3
homeassistant/
  template_sensor.yaml               goes into configuration.yaml
  automation_track_notifications.yaml
  automation_reset_on_startup.yaml
  automation_apply_state.yaml
```
