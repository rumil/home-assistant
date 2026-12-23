# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A **Home Assistant blueprint-publishing repo**, not an HA config directory. It tracks one automation blueprint, `blueprints/switch-light-sync.yaml`. The live HA instance imports it from the file's `source_url` (raw GitHub URL on `main`). Nothing to build; the deliverable is declarative YAML.

Used by 12 automations: 5 **managed** (`hall`, `bedroom`, `living_room`, `office` `_track_lights_sync` and `living_room_dining_table_sync`, all with `restore_previous` + a store) and 7 `*_led_sync` (Shelly, defaults only, no store).

## Deploy loop

1. Edit `blueprints/switch-light-sync.yaml`, commit, push to `main`.
2. HA UI: **Settings → Automations & Scenes → Blueprints → ⋮ → Re-import blueprint**. The MCP tool `ha_manage_blueprints` also has `import`/`save` with `overwrite=True` (not tried yet as of 2026-12-23).

- GitHub's raw CDN caches ~5 minutes.
- New inputs need a `default:`, or every instance breaks. **Removing** an input is safe: HA only checks for missing inputs and ignores extra ones. The managed instances still carry inputs removed on 2026-12-23 (`saved_attributes`, `quiet_recovery`, `reassert_after_turn_on`, `al_off_is_device`, `fixtures_keep_state`).

## Validating changes

- Syntax (`python3` has no `yaml`):
  ```bash
  ruby -ryaml -e 'YAML.add_domain_type("","input"){|t,v| {"input"=>v}}; YAML.load_file("blueprints/switch-light-sync.yaml"); puts "OK"'
  ```
- Behaviour: test on the real engine, not by reading. `uv pip install pytest-homeassistant-custom-component` in a throwaway venv gives a full HA core; mock `LightEntity`/`SwitchEntity` classes keep the real context handling (use `entity.async_set_context` to imitate AL). Real time, not a frozen clock: contexts carry their creation time. Give each process its own blueprint file name; the test config directory is shared. The 2026-12-23 rewrite was checked this way with 52 scenarios.
- Jinja against live state: `ha_eval_template`.

## How the blueprint works (rewritten 2026-12-23)

**One idea: remember the last intent and judge every change against it.** The store (`input_text`) holds `{"state": on|off, "at": <epoch ms>, "c": <context id>}`: the last intent, when it was asked for or last re-sent, and the context of our last switch sync. No brightness or colour: AL owns those.

A light state's **context** tells what it belongs to. HA files every state written within 5 s of a service call under that call's context; otherwise it mints one for the report. The first 10 characters of a context ID are its creation time (ULID).

`mode: parallel`: runs take milliseconds or only wait, and after waiting they stop if `at` has moved. Nothing blocks a wall press and no trigger is dropped. **Do not go back to `mode: single`**; most of the old blueprint (2552 lines) existed to repair the triggers it dropped.

The variable **`event`** is the verdict. Read it first in a trace:

| `event` | When | What happens |
|---|---|---|
| `press` | the switch contradicts the intent and it is not our sync's echo; or `outage_press`; or a change newer than `at` still contradicting after 2 s (`grenton_held`; an older one only means our sync has not reached the switch yet, ~0.7 s) | save, command the light at once, even if it already seems right |
| `light_command` | the light changed in a context newer than `at`; or a minted OFF more than 30 s after the last intent; or an OFF in AL's context < 600 ms after AL's command (a deliberate OFF AL overtook) | save, sync the switch |
| `self_off` | OFF in an old command's or AL's context while the intent is ON | `turn_on transition: 0` |
| `late_on` | ON in an old/AL context, or minted within 30 s of the intent, while the intent is OFF | 1 s, then OFF |
| `late_off` | minted OFF within 30 s of an ON intent | 5 s, then accept the OFF |
| `phantom_on` | minted ON while the intent is OFF | 45 s, then OFF if a power event (CLU restart < 180 s ago, switch unavailable, host boot window); otherwise accept it as a late confirmation |
| `confirmed_late` | minted ON while the intent is ON | AL release only |
| `restore_switch` | switch back from unavailable, no press | switch := intent, light untouched |
| `reconcile` | 60 s after `restart_detected_at` | light and switch := intent if they differ |
| `recovered` | light back from unavailable, or HA start without a host boot | 3 s, then the same |
| `host_boot` | HA start inside the host boot window | see below |
| `follow` | no store: any light or switch recovery, any light change | 1 s, then switch := light |

Rules that are easy to break:
- **Refresh `at` before every command we send.** Otherwise its echo looks like a new intent.
- **A minted OFF is never healed.** A deliberate OFF delivered late looks identical (2026-12-17 and 12-23: the spot was re-lit and stayed on for hours).
- **Group vs lone bulb** (`group_entities` attribute): a Z2M group publishes a command's result at once, so a contrary report in the same context comes from a fixture. A lone bulb publishes only real reports, in command order, so the last report in the newest context is the command's result.
- **Our own switch echo is not a press.** It is recognised by `c`; the first state in that context may even be the echo of an earlier sync. A press within 5 s of a sync finds the switch already in that context.
- No routine re-sends: in 24 turn-offs after the 2026-12-22 fixes no fixture clearly needed a second OFF. Exception: a light still ON 12 s after our OFF gets one more (lone bulb; Z2M waits 10 s for an unanswered command and queues later ones). A fixture that misses a group command and says nothing stays wrong until the next press.

**CLU restart.** The Grenton switch goes unavailable, then to a boot default. `restart_detected_at` on `sensor.grenton_clu_last_boot` is written before those values, but fixtures on the same supply can report ON up to 33 s **before** it is detected, hence the 45 s. It is null after an HA start. Restarts recurred every ~67 h in December 2026.

**Outage press.** `outage_press` honours a press made while the switch was unavailable: no restart detected, unavailable since > 5 min after this automation loaded, and the light unchanged since.

**Host boot** (`glow_level` > 0 and a boot sensor set). Zigbee2MQTT may start minutes after HA while the broker replays stale retained state, `bridge/state` "online" included, so delivery is proven only by the light's `last_updated` moving. The first command is therefore an ON at a level the light does not report yet: the glow level if the intent is OFF, `prime_brightness` if ON. It repeats every 10 s until delivered, re-reading the intent (a press wins), or until the window ends (event `switch_light_sync_recovery_failed`, used by `automation.haos_hardware_zigbee_recovery_failed`). Then the plain OFF (again after 60 s) or ON. With AL, a light that reads OFF is first marked manual, or AL raises the glow level to its own brightness.

## The fixtures (22 × TS0502B, `_TZ3210_xbnztn5i`, no OTA)

- **Never send `light.turn_off` with a transition or `light.turn_on` with brightness 0.** Z2M sends both as `moveToLevelWithOnOff(level 0)`. A fixture that is already off and gets that becomes armed: it switches itself off ~2.3 s after a later turn-on, or at a later command such as an AL colour change. This was the root cause of the "spurious off" (found 2026-12-22). Plain OFFs are harmless in any number. Transitions were removed from Z2M and all automations; fades live in the fixtures (on 1000 ms, off 700 ms).
- **`do_not_disturb: true` on every fixture**, set per fixture (a group-level set does not reach them): they return from a power cut in their previous state. No glow has been seen after CLU restarts since. A full power cut with a host boot is not covered by that observation, so the ON-then-OFF stays there.
- A re-powered fixture can glow at boot level while reporting OFF and ignore plain OFFs; a commanded ON, then OFF, clears it.
- A group's state right after a command is Z2M's assumption, not the fixtures' answer. Groups run `off_state: all_members_off`.
- `living_room_track_spot_1` and `_spot_3` send no onOff reports (2026-12-23 log), so HA cannot see them miss a command.
- Z2M's group record can lose members that still obey the group; compare the HA light's `group_entities` with the room.

## Adaptive Lighting

- AL's contexts contain `:al:`. AL never calls `light.turn_off`.
- With `take_over_control`, a `turn_on` with brightness or colour, or an off→on in a context AL does not know, marks the light manual until it is switched off. `adaptive_lighting.set_manual_control manual_control: false` hands it back. A bare `turn_on` (even with `transition`) never marks it.
- AL's intercept replaces brightness and colour of a `turn_on` to a light that reads OFF. Mark it manual first to send an exact level.
- AL Main's brightness never goes down to `recovery_brightness_threshold`.

## Debugging a live misfire

1. **Trace**: `event`, then `drive`, `sync`, `goal`, `intent`, `at`, `ctx_ms`, `minted`, `new_command`. Managed instances keep 30 traces. The trace's `context.parent_id` is the ID of the triggering state's context, not that state's parent.
2. **Zigbee2MQTT log, early**: `ha_get_logs(source="supervisor", slug="45df7312_zigbee2mqtt", search=…)` is the only per-fixture trail. Use narrow `start_time`/`end_time` windows; a read stops at 500 entries, counted before the search filter. Raw `onOff` reports need Z2M's debug level.
3. **Recorder**: `ha_get_history` on the light, the switch and the store. The logbook garbles AL context IDs and shows no context IDs. Recorder times are local, trace times UTC.

`context.user_id` inside an automation is always `none`; use `trigger.to_state.context`. No user and no parent does not mean "device": voice satellites, HomeKit and time triggers have neither. Only the minted test does.

## Blueprint conventions

- Optional `entity` inputs: reference through a template, not `!input`; an empty `!input` in `target:` fails config load for every instance.
- Bind inputs to `variables:` before using them in Jinja.
- HA nulls every light attribute while the light is off; test for `none` before comparing.
- Color attributes use `color_temp_kelvin`.
- Keep `source_url` stable.
