# Dyness Aquavolt → HBC (native Modbus TCP integration)

Home Assistant package for the **Dyness Aquavolt** battery, exposed through the
`dyness_modbus` custom integration.

Exposes the exact `marstek_m1_*` entities expected by
[Home Battery Control](https://github.com/gitcodebob/marstek-venus-rs485-node-red),
so the HBC Node-RED flows and dashboard drive the Dyness like a Marstek battery.

No cloud integration and no vendor app dependency.

## Install

1. Install the **Dyness Aquavolt Modbus** integration (HACS → *Dyness Aquavolt
   Modbus*) and add the device: *Settings → Devices & Services → Add Integration*.
   Enter the inverter IP, Modbus TCP port (usually `502`), unit id `1`, and set
   **Device name** to `M1 Dyness Aquavolt Modbus`.
2. The device name becomes the entity-id prefix, so you get
   `sensor.m1_dyness_aquavolt_modbus_battery_power`,
   `number.m1_dyness_aquavolt_modbus_ems_power_set`, and so on. Verify in
   **Developer Tools → States** by filtering on `battery_power`.
3. If you used a different device name, replace **all** occurrences of
   `m1_dyness_aquavolt_modbus` in `dyness_aquavolt_m1_hbc.yaml` with your
   prefix (`m1_` normally stays — the `marstek_m1_*` names are the HBC
   contract and only the *sources* change).

   Note: renaming the device later does **not** retroactively change entity IDs,
   so the prefix stays whatever it was when the integration was first added.
4. Copy the file to `/config/packages/` (same folder as the HBC packages).
5. Make sure `configuration.yaml` loads packages, e.g.
   `homeassistant: packages: !include_dir_named packages`.
6. Restart Home Assistant (or reload *Template*, *Input helpers*, *Scripts*).
7. Set `input_number.marstek_m1_dyness_battery_capacity_kwh` to your pack size
   (e.g. `5.12`), otherwise *Remaining capacity* is meaningless.
8. Optionally set `input_text.marstek_m1_dyness_product_name`.
9. Do **not** also load a Marstek Venus m1 package — entity IDs collide.

## How control works

HBC is in control only while `select.marstek_m1_rs485_control_mode` is
`enable`. The Dyness side then needs **two** registers: the operation mode
(`battery_priority`) and the EMS power mode, which selects direction.

| HBC action | Operation mode (25243) | EMS power mode (27511) | EMS power set (27512) |
| --- | --- | --- | --- |
| control `disable`, battery **charging/discharging** | left as-is | `battery_standby` (8) | `0` |
| control `disable`, battery **already idle** | left as-is | left as-is | — |
| Forcible `charge` + power | `battery_priority` | `charge_bat` | clamped magnitude |
| Forcible `discharge` + power | `battery_priority` | `discharge_bat` | clamped magnitude |
| Forcible `stop` / power `0` | `battery_priority` | `conserve` | `0` |
| control `enable` but `rated_power` unknown | — | — | **nothing is written** |
| `select.marstek_m1_backup_function` | — | — | `switch.<prefix>_backup_function` (25252) |
| `number.marstek_m1_charge_to_soc` | — | — | `number.<prefix>_charge_to_soc` (25362), if enabled |

`auto` is **never** written by this package.

On release, the battery is stopped **only if it is actually active**: the script
reads `select.<prefix>_ems_power_mode` and acts only when it is `charge_bat` or
`discharge_bat`. If it is already idle (`conserve`, `auto`, `battery_standby`,
`stopped`, or unknown) nothing is written, so a release does not disturb a
battery that is already doing nothing. The operation mode is left untouched.

To treat more EMS modes as "active", extend the list:

```jinja
states('select.m1_dyness_aquavolt_modbus_ems_power_mode')
    in ['charge_bat', 'discharge_bat']
```

and the end state is one variable, `stop_mode: battery_standby` (change to
`conserve` if you prefer idle-in-economic-mode).

Without `rated_power` there is no trustworthy ceiling, so the script leaves the
battery exactly as it is and waits for the next trigger. That matters because
`rated_power` polls on the low (60 s) interval, so it is briefly `unknown` after
every HA restart or integration reload.

`conserve` is the idle mode: the battery stays in HBC control but moves no
power, instead of dropping back to `auto` (self-use) and fighting the
controller.

While a charge or discharge is written, the setpoint is written **before** the
EMS mode, so the battery never switches direction with a stale setpoint.

### The 20 % / 90 % SOC sliders are the battery's own gates

HBC keeps these in `input_number.house_battery_strategy_charge_target_soc` (90)
and `input_number.house_battery_strategy_sell_target_soc` (20). They are the
single source of truth — this package writes them straight to the inverter:

| HBC helper | Dyness number | Register | Value on 2026-12-03 |
| --- | --- | --- | --- |
| `input_number.house_battery_strategy_charge_target_soc` | `number.<prefix>_grid_charge_soc_limit` | 25362 `BattSOCMaxCharge` | 90 % |
| `input_number.house_battery_strategy_sell_target_soc` | `number.<prefix>_grid_discharge_soc_limit` | 25356 `BattSOCUnderMin` | 20 % |

The off-grid SOC limits (registers 25358 / 25363) stay in the integration only,
**disabled by default** — there is no HBC counterpart for them.

`script.dyness_aquavolt_m1_apply_soc_limits` does the writes;
`automation.dyness_aquavolt_m1_soc_limits_from_hbc` fires on either helper
changing and on HA start. It is skipped while
`switch.<prefix>_read_only_mode` is on, and each write is `has_value()`-guarded,
so a missing entity is ignored instead of failing the run.

### Register 27512 is unsigned

Protocol v1.15 defines `EMSPowerSet` as **U16, [0–60000] W**. Direction is chosen
by `EMSPowerMode`, not by sign. This package always writes a **positive
magnitude** and selects the mode. Never write negative values to 27512.

### The power ceiling is `rated_power`, read from the device

Nothing in this package assumes a wattage. The ceiling is
`sensor.<prefix>_rated_power` (register 1), read at runtime by:

- the control script: `effective = min(HBC helper, device capability, rated_power)`
- the four power `number` entities: their `max` is a **template**,
  `{{ states('sensor.<prefix>_rated_power') | int(60000) }}`, so the slider ends
  at whatever the inverter reports
- `number.marstek_m1_max_charge_power` / `_max_discharge_power`: their value is
  `rated_power` until HBC or you set one

`rated_power` is only ever **read** — this package never repurposes it.

Two static bounds remain, neither of them a device assumption:

- the underlying `input_number` helpers use `max: 60000`, the protocol maximum
  for register 27512 (`input_number` cannot template its bounds). The effective
  ceiling still comes from the templated `max` above and the script clamp.
- **799 W** is the fallback used by the script when `rated_power` is
  momentarily unavailable (HA restart, integration reload). It is not a cap.

`sensor.marstek_m1_max_charge_power_number` / `_max_discharge_power_number`
report `min(BMS current limit × battery voltage, rated_power)`.

The `step` on the power entities is `1 W`, so HBC's computed wattages are never
rounded away.

### Power sign contract

HBC/Marstek uses **charge = positive, discharge = negative**.
Dyness register 172 (`battery_power`) uses the opposite sign, so
`sensor.marstek_m1_battery_power` inverts it. Raw polarity stays available on
`sensor.<prefix>_battery_power`.

`sensor.marstek_m1_ac_power` (dashboard **M1 Power**) is mapped to
`sensor.<prefix>_ac_active_power` (register 133).

## Mode mapping reference

Every HBC control, and exactly what it does to the Dyness. **Rows marked
*not mapped* are accepted but have no effect on the battery** — they only mirror
a helper so HBC's UI stays consistent.

### Controls written by HBC → Dyness

| HBC control | HBC value | Dyness write | Register |
| --- | --- | --- | --- |
| `select.marstek_m1_rs485_control_mode` | `enable` | **Marstek-side flag only** — it has no Dyness counterpart and writes nothing by itself; it gates the rows below | — |
| | `disable` | if `charge_bat`/`discharge_bat`: `EMS Power Set` = 0, `EMS Power Mode` = `battery_standby` (8). If already idle: **nothing** | 27512, 27511 |
| `select.marstek_m1_forcible_charge_discharge` | `charge` | `Operation Mode` = `battery_priority` (6), `EMS Power Mode` = `charge_bat` (11), `EMS Power Set` = clamp | 25243, 27511, 27512 |
| | `discharge` | `Operation Mode` = `battery_priority` (6), `EMS Power Mode` = `discharge_bat` (12), `EMS Power Set` = clamp | 25243, 27511, 27512 |
| | `stop` | `Operation Mode` = `battery_priority` (6), `EMS Power Mode` = `conserve` (6), power `0` | 25243, 27511, 27512 |
| `number.marstek_m1_forcible_charge_power` | W | magnitude requested while `charge` | 27512 |
| `number.marstek_m1_forcible_discharge_power` | W | magnitude requested while `discharge` | 27512 |
| `number.marstek_m1_max_charge_power` | W | upper clamp for `charge` | 27512 |
| `number.marstek_m1_max_discharge_power` | W | upper clamp for `discharge` | 27512 |
| `select.marstek_m1_backup_function` | `enable` / `disable` | `switch.<prefix>_backup_function` on/off | 25252 |
| `number.marstek_m1_charge_to_soc` | % | `number.<prefix>_grid_charge_soc_limit` (25362), only if that entity is enabled | 25362 |
| `input_number.house_battery_strategy_charge_target_soc` | % | `number.<prefix>_grid_charge_soc_limit` (25362) via `script.dyness_aquavolt_m1_apply_soc_limits` | 25362 |
| `input_number.house_battery_strategy_sell_target_soc` | % | `number.<prefix>_grid_discharge_soc_limit` (25356) via the same script | 25356 |
| `select.marstek_m1_user_work_mode` | `manual` / `anti-feed` / `ai` | **not mapped** — informational only | — |
| `input_number.marstek_m1_charging_cutoff_capacity` | % | **not mapped** — HBC-internal strategy limit | — |
| `input_number.marstek_m1_discharging_cutoff_capacity` | % | **not mapped** — HBC-internal strategy limit | — |

`switch.<prefix>_read_only_mode` is deliberately **not** in this table: it is a
local integration guard, not an HBC ↔ Dyness mapping, and nothing in HBC ever
needs to touch it.

### Node-RED master switch → the gate above

| Master switch mode | `rs485_control_mode` | `user_work_mode` | Effect on the Dyness |
| --- | --- | --- | --- |
| *Full control* | `enable` | (unchanged) | HBC charges/discharges |
| *Manual control* | `disable` | `manual` | **battery is stopped** (if it was active) |
| *Marstek control* | `disable` | (unchanged) | **battery is stopped** (if it was active) |

In the two `disable` rows the Dyness receives no further commands, so it stays
in whatever EMS mode the release left it (`battery_standby`). That is
deliberate, but it is also the most common reason a battery "does nothing" while
HBC is running: check the master switch first.

### Inverter state, Dyness → HBC

`select.<prefix>_operation_mode` is **not** used as the source of
`sensor.marstek_m1_inverter_state`; register 173 (`battery_mode`) is.

| Dyness `battery_mode` (173) | `sensor.marstek_m1_inverter_state_number` | `sensor.marstek_m1_inverter_state` |
| --- | --- | --- |
| `Charging` | 2 | `Charge` |
| `Discharging` | 3 | `Discharge` |
| `Standby` | 1 | `Standby` |
| `Waiting for charge` | 1 | `Standby` |
| `Waiting for discharge` | 1 | `Standby` |
| `No battery / disconnected` | 4 | `Fault` |
| anything else / unknown | 5 | `Idle` |

## Read-only interlock

`switch.<prefix>_read_only_mode` blocks **every** Modbus write in the
integration while it is ON (`number`, `select`, `switch` and `button` entities
all refuse, and the coordinator refuses as a second line of defence). Reads keep
working, so all sensors stay live.

The switch is local state, not a register, so:

- it keeps working when the inverter is offline, and
- it can **always** be switched off again, even while it is blocking - there is
  no way to lock yourself out.

No write reaches Modbus while it is on; blocked actions raise a
`HomeAssistantError` that names the entity, which shows up as a red toast in the
UI and as a warning in the log.

**Use it while commissioning this mapping**: turn it on, watch the entities the
scripts target, then turn it off.

## Entities this package provides

All are the `marstek_m1_*` names HBC expects. Nothing named `marstek_m1_*` is
created by HBC itself except the two cutoff-capacity inputs, which this package
deliberately does not redefine.

| Entity | Source |
| --- | --- |
| `sensor.marstek_m1_device_name` | `input_text` helper |
| `sensor.marstek_m1_battery_power` | reg 172, sign inverted |
| `sensor.marstek_m1_ac_power` | reg 133 |
| `sensor.marstek_m1_battery_state_of_charge` | reg 2010 |
| `sensor.marstek_m1_battery_voltage` | reg 170 |
| `sensor.marstek_m1_battery_total_energy` | capacity helper (no kWh register exists) |
| `sensor.marstek_m1_battery_remaining_capacity` | SOC × capacity |
| `sensor.marstek_m1_max_charge_power_number` | min(reg 25353 × reg 170, reg 1) |
| `sensor.marstek_m1_max_discharge_power_number` | min(reg 25355 × reg 170, reg 1) |
| `sensor.marstek_m1_inverter_state_number` | reg 173 (text) → Marstek code |
| `sensor.marstek_m1_inverter_state` | derived text |
| `select.marstek_m1_rs485_control_mode` | helper → script |
| `select.marstek_m1_user_work_mode` | helper (informational) |
| `select.marstek_m1_forcible_charge_discharge` | helper → script |
| `select.marstek_m1_backup_function` | helper → script |
| `number.marstek_m1_forcible_charge_power` | helper |
| `number.marstek_m1_forcible_discharge_power` | helper |
| `number.marstek_m1_max_charge_power` | helper (clamped) |
| `number.marstek_m1_max_discharge_power` | helper (clamped) |
| `number.marstek_m1_charge_to_soc` | helper → reg 25362 |

## Register map used

| Purpose | Register(s) |
| --- | --- |
| Rated power (the ceiling) | 1 |
| Operation mode (`battery_priority` / `self_use`) | 25243 |
| EMS mode / setpoint | 27511 / 27512 |
| EMS mode effective time | 27547 (0 = permanent) |
| Exit mode when the EMS mode expires | 27548 |
| TOU slot 1–4 (start, end, power W, weekdays) | 27515–27530 |
| Force-charge SOC start / stop | 27531 / 27532 |
| Clear all economic (TOU) schedules | 27533 (write `1`) |
| Max charge / discharge current | 25353 / 25355 (0.1 A) |
| Charge-to-SOC | 25362 |
| Battery power / mode / SOC / voltage | 172 / 173 / 2010 / 170 |
| AC power total | 133 |
| Backup function | 25252 |

TOU time values are `HHMM` (e.g. `0730` = 07:30). The weekday register is a
bitmask: high byte `0xFF` = slot enabled, bits 0–6 = Sunday…Saturday
(`0xFF7F` = every day). TOU power is **signed watts** (negative = charge).

## Safety

- Every write is clamped to `rated_power` (register 1, read at runtime), falling
  back to **799 W** only when that sensor is unavailable. Start at ~300 W and
  raise gradually.
- Charge/discharge current limits still apply on the device
  (registers 25353 / 25355).
- Only expose Modbus on a trusted private network.
- Do not run a second Modbus poller against the same inverter.

## Troubleshooting

- **Entities show `unknown`:** the prefix is wrong. Re-check step 2/3.
- **Charge/Sell does nothing:** `select.marstek_m1_rs485_control_mode` must be
  `enable`; check `select.<prefix>_ems_power_mode` actually changed **and** that
  `select.<prefix>_operation_mode` is `battery_priority` (the EMS mode is ignored
  in `self_use`).
- **Every write is refused with "Read-only mode is on":** turn off
  `switch.<prefix>_read_only_mode`.
- **Nothing is written at all, the EMS mode stays where it was:**
  `rated_power` is unknown — check `sensor.<prefix>_rated_power` and the
  integration connection. The script deliberately does not fall back to `auto`.
- **EMS mode drops to `auto` on its own:** this package never writes `auto`.
  Check `number.<prefix>_ems_power_mode_effective_time` (reg 27547) — if it is
  not `0`, the inverter leaves the EMS mode by itself after that many seconds
  and falls back to `select.<prefix>_exit_mode_set` (27548). Set 27547 to `0`
  for permanent control.
- **Battery stays in standby after disabling control:** that is intended when it
  was charging/discharging at the moment of release. Re-enable control, or set
  `select.<prefix>_operation_mode` / the app to your normal self-use schedule.
- **Battery returns to self-use after a while:** `EMS mode effective time`
  (reg 27547) may be non-zero; set it to `0` for permanent control.
- **Inverter state always says Standby:** register 173 is a *text* sensor
  (`Charging`, `Discharging`, …); the mapping in this package handles that.

## Validating before deploying

This file is validated outside Home Assistant by rendering every template with
stubbed HA helpers (`states()`, `is_number()`, `has_value()`) and asserting:

- all entity references resolve against the integration, HBC, or this package
- 20 template `unique_id`s, unique, all `marstek_m1_*`
- no helper collides with HBC's `input_number.marstek_m1_*_cutoff_capacity`
- every entity the Node-RED flows and dashboard read/write is provided
- the control script picks the right branch and setpoint in all 8 edge cases
  (disabled, unknown rated power, charge, discharge, stop, zero request, and
  clamping by both the helper and the device)
