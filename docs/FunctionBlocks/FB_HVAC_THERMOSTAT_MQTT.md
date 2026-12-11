## FB_HVAC_THERMOSTAT_MQTT
<!-- fb-badge:start -->
![MQTT Discovery](https://img.shields.io/badge/MQTT%20Discovery-brightgreen)
<!-- fb-badge:end -->

### **General**

Designed to control the heat requirements in a room. Creates a thermostat entity in Home Assistant that allows control of the desired temperature.

Cooling is opt-in: set `HasCooling := TRUE` where the instance is declared and the block also drives `COOL`, offers the `cool` and `heat_cool` modes and keeps a separate cooling setpoint. Without it the block is a heating thermostat and publishes nothing about cooling. See [Cooling](#cooling).

<!-- fb-interface:start -->
### **Block diagram**

```text
       ┌─────────────────────────┐
       │ FB_HVAC_THERMOSTAT_MQTT │
       ├─────────────────────────┤
REAL ──┤ MEASURED_TEMP       OUT ├── BOOL
REAL ──┤ MEASURED_HUM       COOL ├── BOOL
BOOL ──┤ ENABLED                 │
BOOL ──┤ SENSOR_VALID            │
       └─────────────────────────┘
```

### **Interface**

**Inputs**

| Pin | Type | Default | Description |
|:--|:--|:--|:--|
| `MEASURED_TEMP` | REAL |  | Measured temperature in the room. |
| `MEASURED_HUM` | REAL |  | Measured humidity in the room. |
| `ENABLED` | BOOL | `TRUE` | Enables or disables the thermostat. |
| `SENSOR_VALID` | BOOL | `TRUE` | Whether `MEASURED_TEMP` can be trusted — wire it to the sensor's own health, e.g. `DataAvailable AND NOT Error`. FALSE, or a reading outside -50..80 °C, raises `SensorFault`, forces `OUT` off and publishes `/FAULT`. Defaults TRUE so an existing call site keeps working, but a thermostat left on the default will act on a stale reading from a dead sensor. |

**Outputs**

| Pin | Type | Description |
|:--|:--|:--|
| `OUT` | BOOL | When high the room requires heating. |
| `COOL` | BOOL | When high the room requires cooling. Only ever set with `HasCooling`, and never together with `OUT`. |

### **Methods**

**`FB_init`** — Constructor, overview of the parameters:

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `MinAllowedTemp` | REAL |  | Minimum allowed temperature in the room. If the thermostat is on 'auto' mode the thermostat will heat up the room when the temperature drops below this value. Not possible to set the thermostat to a lower temperature value. |
| `MaxAllowedTemp` | REAL |  | Maximum allowed temperature in the room. Not possible to set the thermostat to a higher temperature value. |
| `Hysteresis` | REAL |  | Allowed temperature delta from the target temperature. If the measured temperature drops below the target temperature minus the hysteresis value the heating will be turned on. Calling this method is optional: the block defaults to 0.5, which matches the `TempStep` the climate entity is announced with. Zero would make the comparison exact, and on a 50 ms task the output chatters at the setpoint. |

**`InitMqtt`** — Enables MQTT on the function block. Call once at startup.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `MQTTPublishPrefix` | POINTER TO STRING |  | Pointer to the MQTT publish prefix used for this block. The function block name is appended automatically. |
| `MQTTSubscribePrefix` | POINTER TO STRING |  | Pointer to the MQTT subscribe prefix used for this block. The function block name is appended automatically. |
| `pMqttPublishQueue` | POINTER TO FB_MQTT_PUBLISH_QUEUE |  | Pointer to the shared MQTT queue that carries messages to the broker. |
| `pMqttCallbackCollector` | POINTER TO MQTT.CallbackCollector |  | Pointer to the callback collector this block registers with to receive subscription messages. |

**`InitMqttDiscovery`** — Publishes a Home Assistant MQTT discovery config so the entity is created automatically. Call it every cycle after `InitMqtt` until `bInitMqttDiscoveryDone` is set - it does nothing once it is. A block wired by its `FriendlyName` does this itself.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `Device` | POINTER TO FB_PLC_MQTT_DISCOVERY_DEVICE |  | Pointer to the discovery device this entity belongs to, normally `GVL_MQTT.PLC_Device`. |
| `Name` | STRING(255) |  | Name shown in the Home Assistant front-end. |
| `TempStep` | REAL |  | Step size for the target temperature in the Home Assistant thermostat card. |
| `overruleId` | STRING(255) | `''` | Overrides the generated entity id. Leave empty to derive it from the function block name. |

**`PublishReceived`** — Callback method called by the callback collector when a message is received on the subscribed topic by the callback collector.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `Data` | MQTT.CALLBACK_DATA |  | Received message, supplied by the callback collector. |
<!-- fb-interface:end -->

### **Setpoint and mode on a new instance**

The heating setpoint and the mode are `VAR PERSISTENT`, so Home Assistant's last choice survives a power cycle. When a thermostat instance is added to a controller whose retain area already holds data, both read 0 - a setpoint of 0 °C and mode `off` - whatever initialiser the block or the instance gives them. A thermostat switched to `heat` in that state never calls for heat, because every room is above 0 °C.

The block therefore seeds them the first time it runs, from two ordinary members that take effect where the instance is declared:

| Member | Type | Default | Seeds |
|:--|:--|:--|:--|
| `rDefaultDesiredTemp` | REAL | `20` | the heating setpoint, kept within `MinAllowedTemp`..`MaxAllowedTemp` |
| `eDefaultHvacMode` | E_HVAC_MODE | `E_HVAC_MODE.off` | the mode |

```iecst
fbThermostat1 : FB_HVAC_THERMOSTAT_MQTT(17, 24, 0.2) := (
    FriendlyName        := 'Living room',
    rDefaultDesiredTemp := 21,
    eDefaultHvacMode    := E_HVAC_MODE.heat);
```

The seeded setpoint is kept within the instance's `MinAllowedTemp`..`MaxAllowedTemp`, like every setpoint the block accepts: a default outside that range seeds the nearest end of it. The seed fills in only a thermostat whose setpoint is still 0. Every setpoint the block accepts over MQTT is clamped into `MinAllowedTemp`..`MaxAllowedTemp`, so while `MinAllowedTemp` is above zero, 0 means the setpoint was never set. A thermostat that holds a setpoint keeps it and its mode.

The mode is seeded only while it is `off`, so `auto` and `heat` are never replaced. An explicit `off` looks the same as one that was never set, so an `eDefaultHvacMode` other than `off` also applies to a thermostat whose setpoint was never set and whose mode is `off`, on a controller that is already running. With the default `off` the mode is left as it is.

With `MinAllowedTemp` at 0 or below, a setpoint of 0 set from Home Assistant reads the same as a never-set one, and the seeded setpoint can itself be 0 - when `rDefaultDesiredTemp` is 0, or clamps to 0. The seed runs once per instance, so it can replace a setpoint of 0 only the first time the block runs, and a seeded 0 is not seeded again.

When the block wires itself from `FriendlyName`, the seed runs before its first discovery config is published, so the config's initial temperature is the seeded setpoint. A project that calls `InitMqtt` and `InitMqttDiscovery` itself, before the block's first cycle, announces the setpoint the retain area held.

`bPersistentSeeded` records that the seed has run. Like the other persistent members it needs an instance path in the project's persistent variable list (`GVL_PERSISTENT`), one line per instance; *Add all instance paths* in the IDE writes them. Without it the flag is not retained and the seed runs again on each start.

With `HasCooling` the cooling setpoint is seeded separately; see [Cooling](#cooling).

**The persistent mode and `E_HVAC_MODE`.** Changing the values of `E_HVAC_MODE` changes the type of the persistent `eHvacMode`. The build of a project whose persistent variable list was last compiled with the other type stops with *"Incompatible changes in persistent variable list"*, listing each thermostat's `eHvacMode`, and CODESYS warns that those variables will get their initial values after the next download or online change. **Build → Clean all** in the IDE clears the message; rewriting `GVL_PERSISTENT` does not. This holds for every project that takes a new `E_HVAC_MODE`, with `HasCooling` or without.

The expected result on the controller is that each thermostat comes back in mode `off`, with its setpoints kept: only `eHvacMode` is re-initialised, and the seed does not set the mode again, because `bPersistentSeeded` is already TRUE and the setpoint is not 0. Heating then stops until each thermostat's mode is set again, so record each mode before the download and set it again afterwards, in Home Assistant or with a `/MODE` command. If CODESYS instead re-initialises the whole persistent list, every block's persistent members start from their initial values - the thermostats' setpoints (which the seed then fills in from their defaults) and the persistent state of the pumps, burners, covers and dimmers as well.

### **Cooling**

```iecst
fbThermostat1 : FB_HVAC_THERMOSTAT_MQTT(17, 28, 0.2) := (
    FriendlyName            := 'Living room',
    HasCooling              := TRUE,
    rDefaultDesiredCoolTemp := 25);
```

With `HasCooling` the block has two persistent setpoints: `rDesiredTemp` for heating and `rDesiredCoolTemp` for cooling, so switching mode in Home Assistant does not drag one with the other. It offers five modes:

| Mode | `OUT` (heat) | `COOL` | Setpoint Home Assistant shows |
|:--|:--|:--|:--|
| `off` | off | off | single: the heating setpoint |
| `auto` | below `MinAllowedTemp` | off | single: the heating setpoint |
| `heat` | below `rDesiredTemp` | off | single: `rDesiredTemp` |
| `cool` | off | above `rDesiredCoolTemp` | single: `rDesiredCoolTemp` |
| `heat_cool` | below `rDesiredTemp` | above `rDesiredCoolTemp` | a range: low `rDesiredTemp`, high `rDesiredCoolTemp` |

Each comparison uses `Hysteresis` either side of the setpoint. Cooling stops below `MinAllowedTemp`, as heating stops above `MaxAllowedTemp`, and a sensor fault stops both.

Cooling is decided in its own chain after the heating one. The heating comparisons are those of a heating-only thermostat, with `cool` added to the modes that switch `OUT` off and `heat_cool` heating as `heat` does. After both, heating wins: while `OUT` is TRUE, `COOL` is FALSE. That is what keeps `OUT` and `COOL` from ever being high together - in `heat_cool` with the two setpoints inverted, and in the cycle in which a mode change from Home Assistant lands between the two chains - so a caller can OR them to open a zone valve for either direction and hand them separately to a heat source that needs to know which.

The range is kept ordered: a `/DESIRED_TEMP_LOW` above the current high end is clamped to it, and a `/DESIRED_TEMP_HIGH` below the current low end likewise, and the block publishes back the value it kept. In `heat` and `cool` the two setpoints are separate by design and can be set either way round; the interlock above is what keeps that safe in `heat_cool`.

**The cooling setpoint on a new instance.** `rDesiredCoolTemp` is persistent like the heating setpoint and starts at 0 in the same case. With `HasCooling`, a cooling setpoint still at 0 is seeded from `rDefaultDesiredCoolTemp` (default `24`), kept within `MinAllowedTemp`..`MaxAllowedTemp` and not below the heating setpoint. This test runs on every cycle rather than once with the heating seed, so a thermostat that ran before it was given `HasCooling` is seeded too. With `MinAllowedTemp` at 0 or below, a cooling setpoint of 0 set from Home Assistant is therefore seeded again on the next cycle.

**A cooling mode without `HasCooling`.** A thermostat whose mode is `cool` or `heat_cool` while `HasCooling` is FALSE - held in the retain area from when the instance had cooling, or seeded from `eDefaultHvacMode` - is switched to `off` or `heat` respectively, on every cycle, before anything else runs. For `off`, `auto` and `heat` this does nothing. The `/COOL` and range topics such a thermostat published while it had cooling stay retained at the broker until they are deleted by hand.

**Single setpoint or range.** In `heat_cool` the climate entity carries a target range and Home Assistant hides the single setpoint; in every other mode it is the other way round. Home Assistant hides one kind when it *receives* a value on the other, and a retained message is received again on every reconnect, so the block deletes the kind that is not in use with an empty retained payload, which Home Assistant ignores as a value:

- entering `heat_cool` publishes `/DESIRED_TEMP_LOW` and `/DESIRED_TEMP_HIGH` and deletes `/DESIRED_TEMP`;
- leaving it publishes `/DESIRED_TEMP` and deletes `/DESIRED_TEMP_LOW` and `/DESIRED_TEMP_HIGH`;
- after a start, whichever kind is not in use is deleted once, so nothing an earlier mode left retained survives a restart.

Each of these topics, and each delete, is tracked on its own like every other topic of the block: offered again until the publish queue takes it, and a deleted topic is published again whenever its kind becomes the live one.

The block republishes both range ends whenever the thermostat enters `heat_cool`, which should bring the two sliders back in Home Assistant. If the card still shows one slider, reloading the MQTT integration in Home Assistant brings them back.

Without `HasCooling`, `COOL` stays FALSE, the cooling setpoint is never read, `cool` and `heat_cool` are refused on `/MODE`, `/COOL` and the range topics are never published or deleted, and the discovery config is the three-mode one from `CreateClimateEntity`.

**Discovery.** `InitMqttDiscovery` announces the thermostat through the discovery device, and `HasCooling` decides which config:

| | `HasCooling := FALSE` | `HasCooling := TRUE` |
|:--|:--|:--|
| method | `CreateClimateEntity` | `CreateClimateCoolEntity` |
| struct | `MQTT_DISCOVERY_CLIMATE` | `MQTT_DISCOVERY_CLIMATE_COOL` |
| `modes` | `auto`, `off`, `heat` | `auto`, `off`, `heat`, `cool`, `heat_cool` |
| range topics | none | `temp_lo_cmd_t`, `temp_lo_stat_t`, `temp_hi_cmd_t`, `temp_hi_stat_t` on `/DESIRED_TEMP_LOW` and `/DESIRED_TEMP_HIGH` |

Everything else in the two configs is the same. The range topics are what give the Home Assistant entity a target range at all; it reads them once, when the entity is set up. Both methods return TRUE once the config is settled, and `bInitMqttDiscoveryDone` is set from that result either way. Every discovery device carries the struct for the cooling config, `stMqttDiscMsgClimateCool`, next to the others, whether or not any thermostat cools.

**Turning cooling on for a thermostat.**

- `rDesiredCoolTemp` needs a line in the persistent variable list for every thermostat instance, cooling or not, like the other persistent members.
- Set `HasCooling := TRUE` in the IDE when the instance already has an initialiser, such as `:= (FriendlyName := '...')`, and confirm it with a PLCopen export: CODESYS keeps an existing initialiser outside the declaration text, and changing it from a script changes the text only.
- Home Assistant may keep showing the three-mode entity for a thermostat it already knows; reloading the MQTT integration picks up the new config.

### **MQTT publish behavior**

Requires method call `InitMQTT` to enable MQTT capabilities.

| Event                 | Description                         | Topic suffix | MQTT payload | QoS | Retain flag | Published on startup |
| :-------------------- | :---------------------------------- | :----------- | :----------- | :-- | :---------- | :------------------- |
| **output changes: OUT** | A change is detected on output `OUT`. | _(none)_ | `TRUE/FALSE` | 2 | `TRUE` | yes |
| **input changes: MEASURED_TEMP** | A change is detected on input `MEASURED_TEMP`. | `/TEMP` | real value | 2 | `TRUE` | yes |
| **input changes: MEASURED_HUM** | A change is detected on input `MEASURED_HUM`. | `/HUM` | real value | 2 | `TRUE` | yes |
| **target temperature changes** | The desired temperature is changed, either locally or through MQTT. With `HasCooling` it is the setpoint of the current mode: `rDesiredCoolTemp` in `cool`, `rDesiredTemp` otherwise, and it is not published in `heat_cool`. | `/DESIRED_TEMP` | real value | 2 | `TRUE` | yes, outside `heat_cool` |
| **thermostat mode changes** | The thermostat mode is changed. | `/MODE` | `auto`, `off` or `heat`; with `HasCooling` also `cool` or `heat_cool` | 2 | `TRUE` | yes |
| **output changes: COOL** | A change is detected on output `COOL`. Only with `HasCooling`. | `/COOL` | `TRUE/FALSE` | 2 | `TRUE` | yes, with `HasCooling` |
| **range changes** | In `heat_cool`, either end of the range is changed, locally or through MQTT, or the mode becomes `heat_cool`. Only with `HasCooling`. | `/DESIRED_TEMP_LOW`, `/DESIRED_TEMP_HIGH` | real value | 2 | `TRUE` | yes, in `heat_cool` |
| **inactive setpoint deleted** | With `HasCooling`, the setpoint kind not in use is deleted when the mode moves into or out of `heat_cool`, and once after a start. | `/DESIRED_TEMP`, or `/DESIRED_TEMP_LOW` and `/DESIRED_TEMP_HIGH` | empty | 2 | `TRUE` | yes, with `HasCooling` |
| **allowed range is published** | The configured `MinAllowedTemp` / `MaxAllowedTemp` bounds. | `/MIN_TEMP`, `/MAX_TEMP` | real value | 2 | `TRUE` | yes |

MQTT publish topic is a concatenation of the publish prefix and the function block name, followed by the topic suffix listed above where applicable.

The Home Assistant discovery config is offered until the publish queue takes it:
`bInitMqttDiscoveryDone` stays FALSE until then, and the self-wiring prologue calls
`InitMqttDiscovery` again on every cycle. A config that finds its lane full at
startup is therefore announced a little later rather than not at all.

Every topic is published when its value differs from what the publish queue last took,
and recorded only once the queue takes it; one that cannot be queued yet (MQTT not
wired, or its lane full) is offered again on the next cycle. Each topic also owes one
publish after a start, on its own, so a congested lane is offered only what is still
missing. `MODE` and `DESIRED_TEMP` are published from the block's own task in the same
way, including the echo Home Assistant is owed when it sets one: `PublishReceived`
only records the new value and that the echo is owed.

### **MQTT subscribe behavior**

Requires method call `InitMQTT` to enable MQTT capabilities. Commands are executed by the FB if the topic `MQTTSubscribeTopic` matches the MQTT topic and the payload exists in the table below.

| Command                     | Description                                          | expected payload | Additional notes                                                 |
| :-------------------------- | :--------------------------------------------------- | :--------------- | :--------------------------------------------------------------- |
| **Set desired temperature**  | Request to set a specific temperature value. Value expected on the `DESIRED_TEMP` subtopic.                   | any number          | Command executed when the value is between `MinAllowedTemp` and `MaxAllowedTemp`. With `HasCooling` in `cool` mode it sets the cooling setpoint. |
| **Set desired thermostat mode**  | Request to set the thermostat to a specific mode. Value expected on the `MODE` subtopic.                   | `auto`, `off` or `heat`; with `HasCooling` also `cool` or `heat_cool`  | Any other payload is ignored. |
| **Set the range**  | Request to set one end of the `heat_cool` range. Values expected on the `DESIRED_TEMP_LOW` and `DESIRED_TEMP_HIGH` subtopics.  | any number | Only with `HasCooling`. Clamped to `MinAllowedTemp`..`MaxAllowedTemp`. The low end is the heating setpoint, the high end the cooling setpoint. |

MQTT subscription topic is a concatenation of the subscribe prefix variable and the function block name.
