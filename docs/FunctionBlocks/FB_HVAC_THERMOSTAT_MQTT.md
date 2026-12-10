## FB_HVAC_THERMOSTAT_MQTT
<!-- fb-badge:start -->
![MQTT Discovery](https://img.shields.io/badge/MQTT%20Discovery-brightgreen)
<!-- fb-badge:end -->

### **General**

Designed to control the heat requirements in a room. Creates a thermostat entity in Home Assistant that allows control of the desired temperature.

<!-- fb-interface:start -->
### **Block diagram**

```text
       ┌─────────────────────────┐
       │ FB_HVAC_THERMOSTAT_MQTT │
       ├─────────────────────────┤
REAL ──┤ MEASURED_TEMP       OUT ├── BOOL
REAL ──┤ MEASURED_HUM            │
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

### **MQTT publish behavior**

Requires method call `InitMQTT` to enable MQTT capabilities.

| Event                 | Description                         | Topic suffix | MQTT payload | QoS | Retain flag | Published on startup |
| :-------------------- | :---------------------------------- | :----------- | :----------- | :-- | :---------- | :------------------- |
| **output changes: OUT** | A change is detected on output `OUT`. | _(none)_ | `TRUE/FALSE` | 2 | `TRUE` | yes |
| **input changes: MEASURED_TEMP** | A change is detected on input `MEASURED_TEMP`. | `/TEMP` | real value | 2 | `TRUE` | yes |
| **input changes: MEASURED_HUM** | A change is detected on input `MEASURED_HUM`. | `/HUM` | real value | 2 | `TRUE` | yes |
| **target temperature changes** | The desired temperature is changed, either locally or through MQTT. | `/DESIRED_TEMP` | real value | 2 | `TRUE` | yes |
| **thermostat mode changes** | The thermostat mode is changed. | `/MODE` | `auto`, `off` or `heat` | 2 | `TRUE` | yes |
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
| **Set desired temperature**  | Request to set a specific temperature value. Value expected on the `DESIRED_TEMP` subtopic.                   | any number          | Command executed when the value is between `MinAllowedTemp` and `MaxAllowedTemp`. |
| **Set desired thermostat mode**  | Request to set the thermostat to a specific mode. Value expected on the `MODE` subtopic.                   | `auto`, `off` or `heat`  |  |

MQTT subscription topic is a concatenation of the subscribe prefix variable and the function block name.
