# Adaptive Fan Speed Control

A Home Assistant blueprint that automatically sets fan speed based on one or more sensors — temperature, humidity, air quality — and/or a thermostat's deviation from setpoint, with configurable cooldown throttling, polling frequency, and unavailable-sensor handling.

## What it does

- Maps each configured sensor's value — temperature, humidity, an air quality reading (CO2, PM2.5, VOC, AQI, etc.) — or a thermostat's deviation from its setpoint, to a fan speed percentage between a configurable min/max range.
- Auto-detects which mode applies to each sensor from its `device_class`, so you only need to fill in the threshold sliders for whichever mode(s) are relevant — the rest are ignored.
- Supports multiple sensors at once (e.g. a thermostat and an air quality sensor in the same room, or temperature and humidity together) — whichever one currently computes the highest fan speed wins. Nothing gets averaged or diluted: a sensor that's satisfied can never suppress a different sensor's more urgent demand.
- Air quality sensors always bypass the cooldown delay, since an air quality event is more time-sensitive than a comfort-oriented one — every other sensor type respects it normally.
- For humidity specifically, supports both directions: more fan as humidity rises (e.g. a bathroom exhaust fan during a shower), or more fan as humidity falls.
- Turns the fan off only once every configured sensor agrees it's satisfied (and the optional companion heat source, if set, is idle), and (optionally) back on automatically once any one of them crosses back above its threshold.
- Throttles how often speed changes happen (cooldown delay) and how often sensors are even checked (polling frequency), independent of how often the sensors themselves report updates.
- Won't drop a manual fan-on event during an active cooldown — it queues and runs once the cooldown clears, rather than being silently discarded.
- If a sensor becomes unavailable, it's excluded from the calculation rather than treated as a zero — the fan keeps responding to whichever sensors are still healthy, and only freezes at its current speed if every configured sensor goes down at once. An optional companion app notification fires whenever at least one sensor is down (listing which), throttled to once per outage plus a one-time "recovered" notification, if you provide a tracking helper.
- Supports an optional **Ambient Reference Sensor** (e.g. an outdoor temperature sensor, or a home-average temperature/humidity helper) that caps the effective off threshold to what's physically achievable — so if it's 26°C outside, the fan stops trying to push the room below 26°C rather than running at full speed indefinitely toward an impossible target.
- Supports an optional blocking entity (e.g. sleep mode, away mode) with a configurable action — **Pause** (fan coasts at current speed, no adjustments) or **Shut off** (fan turns off immediately when the blocker activates).
- Supports an optional **Companion Heat Source** (e.g. a fireplace thermostat) that runs the fan at a fixed speed while it is heating, with a start delay so short bursts don't run the fan and a stop delay so a short idle doesn't stop it. It competes with the other sensors under the same highest-wins rule, and after the stop delay the fan steps down to whatever the other sensors want.
- Supports an optional custom trigger input for advanced use — e.g. reacting on every native sensor update instead of polling, or a custom sub-minute polling interval.

## Multiple sensors

The Sensors or Thermostat(s) input accepts any number of `sensor.*` and `climate.*` entities. Each one is evaluated completely independently — its own mode detection, its own threshold sliders, its own computed target speed — and the fan is set to whichever of those targets is currently highest. This is deliberately a max, not an average: averaging would let a sensor that's perfectly happy quietly water down a different sensor's urgent demand, which is exactly the failure mode you don't want from a safety-relevant signal like air quality. Concretely: if a thermostat wants 0% (room's comfortable) and an air quality sensor wants 75% (CO2 is climbing), the fan runs at 75% — the comfortable sensor's "0" never gets averaged in, it just loses the comparison. The reverse holds too: a sensor demanding less doesn't get artificially boosted by one demanding more, and a sensor demanding more never gets capped down by one demanding less, regardless of which sensor that happens to be.

The fan only turns off once *every* configured entity's own off-threshold check agrees it's satisfied, and any configured Companion Heat Source is idle. If even one of them still wants the fan on, it stays on at whatever speed the highest-demanding entity currently computes.

Air quality sensors get one more behavioral difference: any configured air quality sensor that's currently active (above its own off threshold) makes the *entire* automation bypass the cooldown for that check, regardless of the Enable Cooldown toggle. The reasoning: the cooldown exists to stop comfort-oriented sensors (temperature, humidity) from making jittery, frequent adjustments, which is fine since comfort drift is slow. Air quality can spike fast, and you don't want it stuck waiting out a cooldown that a different sensor's prior adjustment started. Pair this with a fast Update Check Frequency if air quality response time matters to you — the cooldown bypass only helps if the periodic check itself is also running often.

**Limitation:** since mode detection and threshold sliders are per *type*, not per sensor instance, two sensors of the same type (e.g. two separate humidity sensors) share one set of threshold sliders rather than getting independently configurable ones. This covers combining *different* kinds of sensor in one room (a thermostat plus an air quality sensor, or temperature plus humidity) but not "two humidity sensors with two different setpoints" — that would need a much larger redesign (effectively a separate threshold system per sensor slot), which isn't what this blueprint does.

**Partial vs. full sensor outages:** if some configured sensors are unavailable but at least one is still healthy, the automation keeps operating off whichever ones are still reporting — an unavailable sensor is excluded from the max calculation, not treated as if it were reporting 0. A notification fires either way (if Notify Device is set) listing which sensor(s) are down. Only when *every* configured sensor is unavailable simultaneously does the automation freeze the fan at its current speed, since at that point there's no data left to compute a response from.

## Detected modes

Which mode applies to a given entity, and which threshold inputs actually do anything for it, is auto-detected per entity, not a separate input you set. Blueprints can't conditionally hide or disable inputs, so each mode's thresholds live in their own collapsed section (Temperature, Thermostats, Humidity, Air Quality). Only open the sections for the sensor types you use. Inputs in sections that don't apply to an entity are ignored for it.

- **Climate entity selected → Thermostat Mode.** Deviation Amount and Deviation Off are used, as degrees of deviation from the thermostat's setpoint.
- **Sensor with `device_class: humidity` → Humidity Mode.** Maximum/Minimum/Off Humidity are used, plus the Humidity Direction selector (High or Low — see below).
- **Sensor with an air-quality `device_class`** (`aqi`, `carbon_dioxide`, `carbon_monoxide`, `nitrogen_dioxide`, `nitrogen_monoxide`, `nitrous_oxide`, `ozone`, `pm1`, `pm25`, `pm4`, `pm10`, `sulphur_dioxide`, `volatile_organic_compounds`, `volatile_organic_compounds_parts`) **→ Air Quality Mode.** Maximum/Minimum/Off Air Quality are used. High direction only — more pollutant always means more fan, there's no Low option for this one. Also always bypasses the cooldown delay — see "Multiple sensors" above.
- **Anything else → Temperature Mode (the fallback).** Covers a `device_class: temperature` sensor, but also any sensor with no `device_class` set at all — so a plain temperature sensor needs zero extra configuration, same as before this feature existed.

These used to be a single set of three sliders, reinterpreted depending on what was selected — that turned out to be a real source of bugs (wrong units, wrong slider range, no validation stopping you from setting Min above Max), so each mode gets its own fully separate inputs with their own ranges and defaults.

**A caveat on auto-detection:** since Temperature Mode is the fallback for "nothing else matched," a humidity or air quality sensor that doesn't have its `device_class` attribute set (some custom ESPHome sensors omit this) will silently fall into Temperature Mode and use the wrong sliders, rather than erroring. There's no reliable way to detect this case from inside the automation — a sensor with no `device_class` looks identical whether it's a legitimate plain sensor or a mis-tagged humidity sensor. Worth a quick check in Developer Tools → States that your sensor's `device_class` attribute is what you expect before assuming it's working.

### Humidity Direction

- **High Mode** (default): fan speed increases as humidity rises, and turns off below Off Humidity. This is the shape you want for something like a bathroom exhaust fan reacting to a shower.
- **Low Mode**: fan speed increases as humidity falls instead, and turns off *above* Off Humidity. Useful for the opposite kind of problem — e.g. circulating air when it's gotten too dry.

In both directions, Minimum Humidity must stay numerically smaller than Maximum Humidity — what changes between directions is which end maps to which fan speed (High: Min→min speed, Max→max speed; Low: Min→max speed, Max→min speed), and which side of the range Off Humidity sits on (below Minimum in High Mode, above Maximum in Low Mode). Internally this is done with the same sign-flip technique the blueprint already uses for thermostat Heat/Cool direction, just applied to humidity instead.

### Thermostat mode mechanics

When a thermostat is selected, the direction of the deviation flips automatically with HVAC mode:

- In **Heat** mode, the fan ramps up the further the room runs *below* setpoint.
- In every other mode (Cool, Heat/Cool, Auto, Dry, Fan Only), the fan ramps up the further the room runs *above* setpoint.

Deviation Amount is the deviation (in either direction) that maps to maximum fan speed. Deviation Off is the threshold below which the fan turns off — and it also doubles as the floor of the ramp range, since there's no separate "minimum deviation" input. That's a real simplification compared to the sensor modes: those have three independent thresholds (Off, Min, Max), so there can be a small dead zone between the off threshold and where speed ramping starts. Thermostat mode collapses that into two thresholds, so there's no dead zone — ramping starts immediately above the off threshold.

**Single-setpoint thermostats only.** This relies on the climate entity's `temperature` attribute (a single target). Dual-setpoint thermostats — anything using separate `target_temp_high`/`target_temp_low` instead, typically in a Heat/Cool or Auto mode — don't expose that attribute, so the setpoint value comes back empty. That failure mode is handled gracefully: the same unavailability check used for a missing/unknown sensor also checks whether the thermostat's `temperature` or `current_temperature` attributes are `None`. If either is missing, that entity is excluded from the calculation exactly like an unavailable sensor — leaving the rest of the configured sensors (if any) to drive the fan — rather than computing a deviation against a missing setpoint.

## Ambient Reference Sensor

The Ambient Reference Sensor input accepts an optional single temperature or humidity sensor that represents the ambient conditions physically limiting what the fan can achieve. When set, the effective off threshold for matching sensor types is adjusted so the fan stops trying once the room reaches ambient, rather than continuing to run toward a setpoint that ambient conditions make impossible.

**Temperature / Thermostat** — the most natural use case is an outdoor temperature sensor for a fan pulling in fresh air from outside. If it's 28°C outside, no amount of fan speed will cool a room below 28°C, so the fan turns off when the room reaches 28°C rather than thrashing at 100% indefinitely. A home-average temperature helper (HA's "Combine the state of several sensors" group helper, set to arithmetic mean) works the same way as an indoor ambient reference.

**Humidity** — same idea. If home average humidity is 60%, a bathroom exhaust fan can't reduce the bathroom below 60% no matter how hard it runs. Set the home average humidity helper as the ambient reference and the fan turns off once the bathroom reaches 60%.

The direction is handled automatically per mode:
- Temperature sensors and Thermostat Cool mode: `effective_off = max(configured_off, ambient)` — fan stops when room reaches the higher of the two
- Thermostat Heat mode: `effective_off = max(configured_off, setpoint − ambient)` in deviation space — fan stops when the room reaches ambient from below
- Humidity High mode: `effective_off = max(configured_off, ambient)` — same as temperature
- Humidity Low mode: inverted automatically via the existing sign-flip — fan stops when room rises to ambient from below

If the ambient sensor goes unavailable, the correction silently disables itself and the automation falls back to the configured off thresholds as-is. Air quality sensors are not affected — there's no meaningful physical ceiling for an air quality reading in the same sense.

## Companion Heat Source

For a heat source that should also move air, such as a fireplace or wood stove with a thermostat. Set it as the Companion Heat Source and the blueprint treats it as one more vote in the highest-wins comparison.

- **Climate entity:** counts as heating while its `hvac_action` is `heating`.
- **Binary sensor, switch or toggle:** counts as heating while `on`.
- **While heating:** the fan runs at the Companion Fan Speed (default 60%).
- **Start delay:** if the fan is off and no other sensor wants it, the automation waits for the Companion Start Delay (default 180 seconds). The fan only starts if the heat source is still heating at the end of the wait. If it stops first, the fan never runs. Set the delay to 0 to disable it.
- **Stop delay:** when the heat source stops heating, the fan keeps running at the companion speed for the Companion Stop Delay (default 300 seconds), as long as nothing else wants the fan and it is still at the companion speed. If the heat source starts heating again during the delay, the fan keeps running. Set the delay to 0 to disable it.
- **After the stop delay:** the heat source's vote drops to 0 and the fan steps down to whatever the other sensors want, using the Maximum percentage change setting. If nothing else wants the fan, it turns off.

If the fan is already running for another sensor when heating starts, there is no delay and the fan steps up toward the companion speed. The companion speed is capped at 100% but is not limited by Maximum Fan Speed. While the start or stop delay is waiting, the automation can't process other checks. A sensor that starts wanting the fan during the stop delay is picked up on the first check after it ends. The stop delay only applies when the fan's speed is within one fan step (the fan's `percentage_step`, at least 1%) of the Companion Fan Speed, which is how the blueprint knows the heat source was the one driving the fan, so set the companion speed to a value your fan can actually reach. With the companion active, the fan is also turned on automatically even if Enable auto fan on is off.

## Blocking entity

The blocking entity input disables the automation when the entity is `on`. Two modes are available via the Blocking Entity Action input:

- **Pause** — the automation stops making adjustments. The fan stays at whatever speed it was running when the blocker activated.
- **Shut off** — the fan turns off immediately when the blocker activates and stays off until it deactivates.

In Shut off mode, the fan turns off on the next periodic check cycle rather than instantly, since the blocker entity isn't a trigger by default. For an immediate response (e.g. you want the fan off the moment Quiet Time turns on at midnight), add a state trigger on your blocker entity to the Custom Trigger Override input — set platform to **state**, entity to your blocker entity, and **to** to `on`. That fires the automation the instant the blocker activates, which immediately hits the shutoff branch.

## Installation

1. Settings → Automations & Scenes → Blueprints → Import Blueprint
2. Paste the raw URL to `adaptive_fan_speed_control.yaml` in this repo, or use the import button at the top of the [community forum post](https://community.home-assistant.io/t/adaptive-fan-speed-control/1014995)
3. Create a new automation from the blueprint and fill in your fan, sensors or thermostat, and preferences

## Configuration

Inputs are grouped into sections in the blueprint UI. Basic Setup is open by default and the rest start collapsed.

### Basic Setup

| Input | Description |
|---|---|
| Sensors or Thermostat(s) | One or more `sensor.*` (temperature, humidity, or air quality) and/or single-setpoint `climate.*` entities. Mode is auto-detected per entity, see "Detected modes" above. Combined via max-wins, see "Multiple sensors" above. |
| Fan | The fan entity to control |
| Minimum / Maximum Fan Speed | The speed range the fan will be set to |

### Temperature Sensors

| Input | Description |
|---|---|
| Minimum / Maximum Temperature | Absolute degrees used to map to fan speed. Use the same unit as the sensor. |
| Off Temperature | At or below this, the fan turns off (and optionally back on above it) |

### Thermostats

| Input | Description |
|---|---|
| Deviation Amount | Degrees of deviation from setpoint that maps to maximum fan speed |
| Deviation Off | Degrees of deviation below which the fan turns off. Also the floor of the ramp range. Must be smaller than Deviation Amount. |

### Humidity Sensors

| Input | Description |
|---|---|
| Humidity Direction | High (more fan as humidity rises) or Low (more fan as humidity falls) |
| Minimum / Maximum Humidity | Which end maps to which fan speed depends on Humidity Direction |
| Off Humidity | Below Minimum in High Mode, above Maximum in Low Mode |

### Air Quality Sensors

| Input | Description |
|---|---|
| Minimum / Maximum Air Quality | Reading mapped to fan speed, in whatever unit your sensor reports |
| Off Air Quality | Below this, the fan turns off |

### Timing and Behavior

| Input | Description |
|---|---|
| Enable auto fan on | Whether the fan turns back on automatically once it crosses back above the off threshold |
| Update Check Frequency / Cooldown | How often sensors are re-checked (5 to 60 seconds). Also the cooldown between speed adjustments. |
| Custom Trigger Override (optional) | Add your own trigger(s), e.g. a state trigger on the sensor for every-update reactivity. Adds to the periodic check, does not replace it. |
| Enable Cooldown | Throttle speed changes to the Update Check Frequency. Turn off temporarily while testing, since the cooldown otherwise sleeps through several checks at once, which can make speed changes appear to skip straight to a much later value instead of stepping through the ramp. Air quality sensors always bypass it. |
| Minimum percentage change | Smallest change between current and target speed worth applying |
| Maximum percentage change | Largest speed change allowed per adjustment |

### Blocking Entity

| Input | Description |
|---|---|
| Blocking entity (optional) | If this entity is "on", the automation pauses or shuts off the fan depending on Blocking Entity Action |
| Blocking Entity Action | Pause (fan coasts) or Shut off (fan turns off). For instant shutoff, also add a state trigger on the blocker to Custom Trigger Override, see "Blocking entity" above. |

### Notifications

| Input | Description |
|---|---|
| Notify Device (optional) | Companion app device to notify if a sensor/thermostat becomes unavailable or unreadable |
| Notify State Helper (optional) | An `input_boolean` you create. Tracks notification state so the unavailable notification fires once per outage instead of every check, and enables a one-time "recovered" notification. Leave blank for the old every-check behavior with no recovery notification. |

### Ambient Reference

| Input | Description |
|---|---|
| Ambient Reference Sensor (optional) | A temperature or humidity sensor representing ambient conditions (e.g. outdoor temp, home average humidity). Caps the effective off threshold so the fan stops trying once it reaches ambient. See "Ambient Reference Sensor" above. |

### Companion Heat Source

| Input | Description |
|---|---|
| Companion Heat Source (optional) | A climate entity (heating while `hvac_action` is `heating`) or a binary sensor, switch or toggle (heating while on). See "Companion Heat Source" above. |
| Companion Fan Speed | Fixed fan speed while the heat source is heating (1 to 100%) |
| Companion Start Delay | Seconds the heat source must keep heating before the fan starts, when the fan is off and nothing else wants it (0 to 600 seconds). 0 disables the delay. |
| Companion Stop Delay | Seconds the fan keeps running at the companion speed after the heat source stops heating, when nothing else wants the fan (0 to 1800 seconds). 0 disables the delay. |

## Known limitations

- The Custom Trigger Override is additive, not exclusive — anything added there runs alongside the periodic check, not instead of it. Blueprints can't conditionally disable one static trigger based on another input's value.
- Dual-setpoint thermostats (separate heat/cool targets) aren't supported when a thermostat is selected — see "Thermostat mode mechanics" above for what happens instead.
- Mode is `queued` with a max of 2 (current run + 1 queued) rather than unbounded, so a very fast custom override trigger combined with a long cooldown can't build an unbounded backlog — excess trigger events beyond that are dropped rather than queued indefinitely. The automation sets `max_exceeded: silent`, so these drops (which are expected during the Companion Start and Stop Delay waits) don't write "Maximum number of runs exceeded" warnings to the log. That also means a genuine run backlog from some other cause won't be logged.
- Blueprints can't conditionally hide or disable inputs based on which entities are selected, so each mode's inputs are grouped into collapsed sections instead.
- Threshold sliders are shared per detected type, not per sensor instance — two sensors of the same type in the list (e.g. two humidity sensors) can't have independently configured thresholds. See "Multiple sensors" above.
- Mode detection happens via each sensor's `device_class` attribute, and there's no way to surface "this is the mode I detected for each one" inside the blueprint's own configuration form — blueprint inputs are static and can't be templated against another input's current value, confirmed against HA's own blueprint schema docs (and there's an open, unimplemented feature request for exactly this on HA's GitHub). If you want confirmation of which mode got picked per entity, that only becomes visible after the automation is saved and has run at least once — e.g. via its trace, not during setup.
- Requires Home Assistant 2024.6 or newer for collapsible input sections, plus a reasonably recent release for the `select`/`device`/`entity` selector filter syntax used in the inputs.

## Changelog

| Version | Changes |
|---|---|
| v1.4.0 | Added optional Companion Heat Source (climate entity, binary sensor, switch or toggle) in its own collapsible section, with a fixed Companion Fan Speed, a Companion Start Delay and a Companion Stop Delay. Its vote competes with other sensors under highest-wins and steps down via Maximum percentage change after the stop delay. Added `max_exceeded: silent` to suppress run-limit warnings during the delays. |
| v1.3.0 | Inputs regrouped into collapsible sections (Basic Setup, Temperature, Thermostats, Humidity, Air Quality, Timing and Behavior, Blocking Entity, Notifications, Ambient Reference) so unused sensor types can stay collapsed. Descriptions shortened. Input names and automation logic unchanged, so existing automations keep their saved values. Requires Home Assistant 2024.6 or newer. |
| v1.1.0 | Added Ambient Reference Sensor (outdoor temp / home average) to cap the effective off threshold at what's physically achievable. Added Blocking Entity Action toggle (Pause vs Shut off). Cooldown delay now uses `wait_template` instead of `delay` so it exits immediately if the blocker activates mid-wait, enabling near-instant fan shutoff when combined with a Custom Trigger Override on the blocker entity. |
| v1.0.0 | Initial release — multi-sensor support, Temperature / Humidity / Air Quality / Thermostat modes, max-wins combination, AQ cooldown bypass, partial sensor degradation, notification throttle with recovery notification, change frequency delay toggle. |

## Credits

This blueprint builds on prior work from the Home Assistant community:

- [lennon101](https://community.home-assistant.io/u/lennon101) — original author of [Adaptive fan speed control based on temperature and speed range](https://community.home-assistant.io/t/adaptive-fan-speed-control-based-on-temperature-and-speed-range/678152), which this repo forks and extends.
- [MickW69](https://community.home-assistant.io/u/mickw69) — original idea and code via [Multi-speed Fan Control Based on Temperature](https://community.home-assistant.io/t/multi-speed-fan-control-based-on-temperature/552322), credited by lennon101 as the basis for the original blueprint.

All credit for the original concept and groundwork goes to the above. Bugs introduced in this fork are mine.

---

## Support

If this project saved you some time or you just want to say thanks, a coffee is always appreciated!
 
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-%23FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/schrothdotca)
