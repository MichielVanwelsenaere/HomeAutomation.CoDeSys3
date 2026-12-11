## FB_HVAC_COLLECTOR_MQTT
<!-- fb-badge:start -->
![MQTT Discovery](https://img.shields.io/badge/MQTT%20Discovery-brightgreen)
<!-- fb-badge:end -->

### **General**

Designed to control multiple valves that share the same pump. Valves can be controlled via the thermostat function blocks.

<!-- fb-interface:start -->
### **Block diagram**

```text
                                  ┌────────────────────────────────┐
                                  │     FB_HVAC_COLLECTOR_MQTT     │
                                  ├────────────────────────────────┤
ARRAY [1..ciValveCount] OF BOOL ──┤ THERMOSTAT               VALVE ├── ARRAY [1..ciValveCount] OF BOOL
                           BOOL ──┤ PUMP_MIN_ONTIME_ACTIVE    PUMP ├── BOOL
                           BOOL ──┤ PUMP_FLOW_REQUIRED             │
                                  └────────────────────────────────┘
```

### **Interface**

**Inputs**

| Pin | Type | Default | Description |
|:--|:--|:--|:--|
| `THERMOSTAT` | ARRAY [1..ciValveCount] OF BOOL |  | Heat demand, one element per manifold circuit. When high the valve should be opened and flow provided by the pump. |
| `PUMP_MIN_ONTIME_ACTIVE` | BOOL |  | Wire to the pump's `MIN_ONTIME_ACTIVE`. While it is high the circuits that were last flowing are held open, so the pump is never left turning against a shut manifold. Optional: left unwired it reads FALSE, and with `PUMP_FLOW_REQUIRED` unwired too the valves close the moment demand ends. |
| `PUMP_FLOW_REQUIRED` | BOOL |  | Wire to a heat pump's `FLOW_REQUIRED`. While it is high the circuits that were last flowing are held open, exactly as for `PUMP_MIN_ONTIME_ACTIVE`, so a heat source that runs on after it is told to stop keeps a path for its water. A heat pump's `FLOW_REQUIRED` is TRUE for every run, so one heat pump serving several manifolds needs it gated per manifold. Optional: left unwired it reads FALSE. |

**Outputs**

| Pin | Type | Description |
|:--|:--|:--|
| `VALVE` | ARRAY [1..ciValveCount] OF BOOL | Output for the valve controlled by the thermostat at the same index. |
| `PUMP` | BOOL | Output that should be directed to an HVAC pump function block in order to turn a pump on or off. |

### **Methods**

**`FB_init`** — Constructor, overview of the parameters:

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `ValveCycleTime` | TIME |  | Time required to fully open or close a valve. Pump output will only be switched when at least one valve is fully open. |

**`InitMqtt`** — Enables MQTT on the function block. Call once at startup.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `MQTTPublishPrefix` | POINTER TO STRING |  | Pointer to the MQTT publish prefix used for this block. The function block name is appended automatically. |
| `pMqttPublishQueue` | POINTER TO FB_MQTT_PUBLISH_QUEUE |  | Pointer to the shared MQTT queue that carries messages to the broker. |

**`InitMqttDiscovery`** — Publishes a Home Assistant MQTT discovery config so the entity is created automatically. Call it every cycle after `InitMqtt` until `bInitMqttDiscoveryDone` is set - it does nothing once it is.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `Device` | POINTER TO FB_PLC_MQTT_DISCOVERY_DEVICE |  | Pointer to the discovery device this entity belongs to, normally `GVL_MQTT.PLC_Device`. |
| `NameValve` | ARRAY [1..ciValveCount] OF STRING(100) |  | Name shown in the Home Assistant front-end for each valve, indexed as `THERMOSTAT` and `VALVE` are. An empty name means that circuit is unwired and announces no entity. |
| `DeviceClass` | STRING(100) | `'water'` | Home Assistant device class for the entity. Leave empty for the default. |
<!-- fb-interface:end -->

### **Using it**

The index is part of the interface, not an implementation detail: `THERMOSTAT[1]`
drives `VALVE[1]`, which publishes to `<topic>/Valves/VALVE_1` and appears in Home
Assistant as an entity whose id ends `_VALVE_1`. Renumbering the circuits renames
Home Assistant entities and orphans their retained discovery configs.

Array elements cannot be named as formal parameters, so a caller assigns the
inputs, calls the block, then reads the outputs. `NameValve` likewise travels as a
whole array, so the caller needs somewhere to hold it — with a bound matching
`ciValveCount` in the block.

`InitMqttDiscovery` sets `bInitMqttDiscoveryDone` only once the config of every
named circuit has been taken by the publish queue, so call it until that flag is
set rather than once. A config that finds its lane full at startup is then offered
again on the next cycle; a single call would leave that valve missing from Home
Assistant until the next restart. A retry offers only the circuits whose config has
not been taken yet.

```ST
// declaration
asCollectorValveNames : ARRAY[1..8] OF STRING(100);

// once, at startup, after InitMqtt
asCollectorValveNames[1] := 'Radiator 1';
asCollectorValveNames[2] := 'Radiator 2';

// every cycle, after InitMqtt - a no-op once every named circuit is announced
IF NOT fbPump2Collector.bInitMqttDiscoveryDone THEN
	fbPump2Collector.InitMqttDiscovery(ADR(GVL_MQTT.PLC_Device), asCollectorValveNames);
END_IF

fbPump2Collector.THERMOSTAT[1] := fbThermostat2.OUT;
fbPump2Collector.THERMOSTAT[2] := fbThermostat3.OUT;
fbPump2Collector.PUMP_MIN_ONTIME_ACTIVE := fbPump2.MIN_ONTIME_ACTIVE;

fbPump2Collector();

DO_006 := fbPump2Collector.VALVE[1];
DO_007 := fbPump2Collector.VALVE[2];

fbPump2(IN := fbPump2Collector.PUMP);
```

### **The pump interlock — wire `PUMP_MIN_ONTIME_ACTIVE`**

`FB_HVAC_PUMP_MQTT` holds its output for `MIN_ONTIME` after its `IN` drops, to stop
the pump short-cycling. This block, left to itself, closes every valve in the cycle
demand ends. Put those two together and the pump spends the rest of its minimum
on-time turning against a manifold that is closing — running dry, with nowhere for
the water to go.

Whether it actually got there depended on two timings configured on two different
blocks, with nothing in the code relating them:

> dead-head if the valves close in less than the pump's `MIN_ONTIME`

The reference project sits on the safe side of that by a minute — `ValveCycleTime`
`T#3M` against `MIN_ONTIME` `T#2M` — but nothing defended the margin, and
`ValveCycleTime` is the time a valve takes to **open**. Closing time is not modelled
anywhere, so the margin rested on a physical property the code never sees.

Wiring `PUMP_MIN_ONTIME_ACTIVE` removes the coupling: while the pump is running out
its minimum on-time, the circuits that were last flowing stay open, and they close
once it stops. It is requirement 2.3 of the chain as designed:

    2.2 The heating valve can only turn on the pump once it's fully open
    2.3 The heating valve can only start closing once the pump has completed its
        minimum cycle time

Three things worth knowing about the hold:

- **It cannot latch the pump on.** The hold re-opens valves, but `PUMP` is built
  from `THERMOSTAT`, not from `VALVE`, so the block never re-requests the pump: the
  minimum on-time expires, the input clears, the valves close. Rebuilding `PUMP`
  from `VALVE[]` would close that loop and hold the pump on for ever.
- **It holds the circuits that were flowing**, not an arbitrary one, so the water
  keeps going where it was already going.
- **It publishes.** A held valve reports `TRUE` on MQTT for as long as it is held,
  which is what Home Assistant should see — the valve really is open.

If you leave it unwired, keep the pump's `MIN_ONTIME` shorter than the time the
valves take to close, and be aware that nothing checks it for you. On real hardware
the robust answer is both: wire the interlock **and** fit a differential bypass on
the manifold.

### **A heat source that runs on — wire `PUMP_FLOW_REQUIRED`**

Some heat sources run their own pump and keep moving water after they are told to
stop - a heat pump runs its cycle out. On a manifold with no circulation pump of its
own, the minimum on-time hold above does not cover that: it is measured from when the
unit started, so after a long run it has expired by the time the request drops.

`PUMP_FLOW_REQUIRED` holds the same circuits for as long as it is set, and
`FB_HVAC_HEATPUMP_MQTT.FLOW_REQUIRED` is the signal to wire to it:

```ST
fbManifold.PUMP_FLOW_REQUIRED := fbHeatpump1.FLOW_REQUIRED;
fbManifold();
```

The hold is `PUMP_MIN_ONTIME_ACTIVE OR PUMP_FLOW_REQUIRED`, over the circuits that
were last flowing, and the reasoning above applies equally: it re-opens valves but
never raises `PUMP`, so it cannot latch the heat source on.
`FB_HVAC_HEATPUMP_MQTT.FLOW_REQUIRED` covers its own `MIN_ONTIME_ACTIVE`, so
`PUMP_MIN_ONTIME_ACTIVE` stays unwired on that manifold.

`FLOW_REQUIRED` is TRUE for every run of the heat pump, not only the runs this
manifold asked for. Give each manifold its own heat pump, or gate the signal per
manifold with whether that manifold took part in the run: a manifold with no demand
of its own would otherwise reopen the circuits it last held. See
[FB_HVAC_HEATPUMP_MQTT](./FB_HVAC_HEATPUMP_MQTT.md) for the full wiring.

### **MQTT publish behavior**

Requires method call `InitMQTT` to enable MQTT capabilities. 

| Event                 | Description                         | MQTT payload | QoS                                  | Retain flag                          | Published on startup                 |
| :-------------------- | :---------------------------------- | :----------- | :----------------------------------- | :----------------------------------- | :----------------------------------- |
| **output changes: VALVE_X** | A change is detected on output `VALVE_X`. | `TRUE/FALSE` | 2 | `TRUE` | yes |

MQTT publish topic is a concatenation of the publish prefix and the function block name.

Each valve is published when its state differs from the state last published for it,
and that record advances only once the publish queue has taken the message. A
transition that cannot be queued yet (MQTT not wired, or the lane full) is therefore
still pending on the next cycle, which matters for a valve that opens once and then
stays open. Each circuit also owes one publish after a start, on its own, so a retry
offers only the circuits still missing.
