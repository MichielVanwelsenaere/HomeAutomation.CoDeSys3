## FB_HVAC_HEATPUMP_MQTT
<!-- fb-badge:start -->
![MQTT Discovery](https://img.shields.io/badge/MQTT%20Discovery-brightgreen)
<!-- fb-badge:end -->

### **General**

Designed to control a heat pump, or any other heat source that can both heat and
cool, with two request signals and a direction. It is the reversible counterpart of
`FB_HVAC_BURNER_MQTT`: the same minimum on- and off-time through the same OSCAT
actuator, the same MQTT and discovery treatment, and two things a burner does not
need - a direction that changes only between runs, followed by a lockout, and a
signal that keeps a flow path open after the unit is told to stop.

The block drives nothing itself. It exposes `HEAT_REQUEST`, `COOL_REQUEST` and
`MODE`, and the installation decides which contacts they switch.

<!-- fb-interface:start -->
### **Block diagram**

```text
       ┌─────────────────────────────┐
       │    FB_HVAC_HEATPUMP_MQTT    │
       ├─────────────────────────────┤
BOOL ──┤ HEAT_IN        HEAT_REQUEST ├── BOOL
BOOL ──┤ COOL_IN        COOL_REQUEST ├── BOOL
       │                        MODE ├── E_HVAC_MODE
       │           MIN_ONTIME_ACTIVE ├── BOOL
       │                    CONFLICT ├── BOOL
       │                    SETTLING ├── BOOL
       │               FLOW_REQUIRED ├── BOOL
       └─────────────────────────────┘
```

### **Interface**

**Inputs**

| Pin | Type | Default | Description |
|:--|:--|:--|:--|
| `HEAT_IN` | BOOL |  | Heat wanted. On a manifold: the manifold's `PUMP` AND any zone asking for heat, so the valves have had their travel time first. |
| `COOL_IN` | BOOL |  | Cooling wanted, wired the same way from the zones' `COOL`. Leave it unwired on a heating-only system. |

**Outputs**

| Pin | Type | Description |
|:--|:--|:--|
| `HEAT_REQUEST` | BOOL | Run the unit, heating. Follows the actuator in the committed direction: it holds for the minimum on-time, and never moves to `COOL_REQUEST` while the unit runs. |
| `COOL_REQUEST` | BOOL | Run the unit, cooling. Follows the actuator in the committed direction: it holds for the minimum on-time, and never moves to `HEAT_REQUEST` while the unit runs. |
| `MODE` | E_HVAC_MODE | The committed direction: `heat` or `cool`, never `off` or `auto`. It changes only while the unit is off and `FLOW_REQUIRED` has fallen, and a request in the new direction waits `tModeChangeLockout` after it, so a mode contact driven from it never switches under a running unit. It is `heat` after a PLC start or download, until a cooling demand commits `cool`. |
| `MIN_ONTIME_ACTIVE` | BOOL | TRUE while the unit runs and its demand has been up for less than `tMinOntime`, or has gone - the same signal `FB_HVAC_PUMP_MQTT` has. A start delayed by `tMinOfftime` shortens it, and it is never TRUE while the unit is off. `FLOW_REQUIRED` covers it: wire that to a manifold, not this. |
| `CONFLICT` | BOOL | Heat and cooling are wanted at once - the raw state, not debounced. No run starts. A run in progress rides out a conflict shorter than `ctConflictDebounce` (1 minute), and ends after a longer one as on any loss of demand, after its minimum on-time. `MODE` stays where it is. |
| `SETTLING` | BOOL | Waiting out `tModeChangeLockout` after `MODE` changed, or after a PLC start or download. No run starts while it is set. `MODE` is `heat` after a start, so a first cooling run waits for the lockout after `COOL_IN` commits `cool`. |
| `FLOW_REQUIRED` | BOOL | TRUE for the whole run and for `tFlowHoldAfterStop` after it. Wire it to `FB_HVAC_COLLECTOR_MQTT.PUMP_FLOW_REQUIRED`. It is TRUE for every run, so give each manifold its own heat pump, or gate it per manifold: a manifold with no demand of its own would reopen its held circuits. |

### **Methods**

**`FB_init`** — CODESYS constructor. These parameters are supplied in the instance declaration, not by calling a method, and are applied once at startup.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `tMinOntime` | TIME |  | Minimum on-time of the unit, so it does not short-cycle. |
| `tMinOfftime` | TIME |  | Minimum off-time of the unit, so it does not short-cycle. Also counted from a PLC start or download. |
| `tModeChangeLockout` | TIME |  | How long no run starts after `MODE` changes, and after a PLC start or download, so a reversible unit can turn its cycle around. Make it at least the manifold's `ValveCycleTime`. |
| `tFlowHoldAfterStop` | TIME |  | How long `FLOW_REQUIRED` stays TRUE after the request drops, while the unit runs its cycle out. `MODE` cannot change until it has passed. |

**`InitMqtt`** — Enables MQTT on the function block. Call once at startup.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `MQTTPublishPrefix` | POINTER TO STRING |  | Pointer to the MQTT publish prefix used for this block. The function block name is appended automatically. |
| `pMqttPublishQueue` | POINTER TO FB_MQTT_PUBLISH_QUEUE |  | Pointer to the shared MQTT queue that carries messages to the broker. |

**`InitMqttDiscovery`** — Publishes a Home Assistant MQTT discovery config so the entity is created automatically. Call it every cycle after `InitMqtt` until `bInitMqttDiscoveryDone` is set - it does nothing once it is. A block wired by its `FriendlyName` does this itself.

| Parameter | Type | Default | Description |
|:--|:--|:--|:--|
| `Device` | POINTER TO FB_PLC_MQTT_DISCOVERY_DEVICE |  | Pointer to the discovery device this entity belongs to, normally `GVL_MQTT.PLC_Device`. |
| `Name` | STRING(255) |  | Name shown in the Home Assistant front-end. |
| `DeviceClass` | STRING(100) | `'running'` | Home Assistant device class for the entity. Leave empty for the default. |
| `overruleId` | STRING(255) | `''` | Overrides the generated entity id. Leave empty to derive it from the function block name. |
<!-- fb-interface:end -->

### **Using it**

A heat pump usually runs its own circulation pump, so on a floor heating manifold
there is no pump of the manifold's own between the valves and the unit. The order
that matters is then:

1. a zone asks for heat or cooling, and its valve opens at once;
2. the manifold's `PUMP` rises after `ValveCycleTime`, when the valve is open;
3. only then is the heat pump asked for anything;
4. when the request drops, the circuits that were flowing stay open for
   `tFlowHoldAfterStop`, while the unit runs its cycle out.

Within one direction there is an exception the collector has in Scenarios B and C
too: when one zone stops in the same cycle another starts, the manifold's `PUMP`
never falls, so the new zone's valve gets no lead before it carries water.

The lead is the collector's `ValveCycleTime`. The hold needs
`PUMP_FLOW_REQUIRED` wired from `FLOW_REQUIRED`, and `HEAT_IN` and `COOL_IN` taken
from the manifold's `PUMP`. Both are the caller's wiring. Three zones on one
manifold and one heat pump:

```ST
// declaration
fbZone1 : FB_HVAC_THERMOSTAT_MQTT(17, 24, 0.2) := (FriendlyName := 'Zone 1', HasCooling := TRUE);
fbZone2 : FB_HVAC_THERMOSTAT_MQTT(17, 24, 0.2) := (FriendlyName := 'Zone 2', HasCooling := TRUE);
fbZone3 : FB_HVAC_THERMOSTAT_MQTT(17, 24, 0.2) := (FriendlyName := 'Zone 3', HasCooling := TRUE);
(* ValveCycleTime: the valves' travel time, and so the lead before any request. *)
fbManifold : FB_HVAC_COLLECTOR_MQTT(T#4M);
(* Minimum on-time, minimum off-time, mode-change lockout, flow hold. The
   lockout is at least ValveCycleTime - see "Direction changes" below. *)
fbHeatpump1 : FB_HVAC_HEATPUMP_MQTT(T#10M, T#10M, T#4M, T#5M) := (FriendlyName := 'Heat pump');
bAnyHeat : BOOL;
bAnyCool : BOOL;

// every cycle
fbZone1(...);
fbZone2(...);
fbZone3(...);

// Either direction opens a circuit: the water has to reach the room whichever way
// it is being conditioned. A thermostat never sets OUT and COOL together.
fbManifold.THERMOSTAT[1] := fbZone1.OUT OR fbZone1.COOL;
fbManifold.THERMOSTAT[2] := fbZone2.OUT OR fbZone2.COOL;
fbManifold.THERMOSTAT[3] := fbZone3.OUT OR fbZone3.COOL;

// Hold the circuits that were flowing while the heat pump still moves water.
fbManifold.PUMP_FLOW_REQUIRED := fbHeatpump1.FLOW_REQUIRED;
fbManifold();

// PUMP says the water has somewhere to go; the direction comes from the zones.
bAnyHeat := fbZone1.OUT OR fbZone2.OUT OR fbZone3.OUT;
bAnyCool := fbZone1.COOL OR fbZone2.COOL OR fbZone3.COOL;
fbHeatpump1(
	HEAT_IN := fbManifold.PUMP AND bAnyHeat,
	COOL_IN := fbManifold.PUMP AND bAnyCool);

// The installation's own outputs, for example:
DO_HEATPUMP_RUN  := fbHeatpump1.HEAT_REQUEST OR fbHeatpump1.COOL_REQUEST;
DO_HEATPUMP_COOL := fbHeatpump1.MODE = E_HVAC_MODE.cool;
```

The manifold is called before the heat pump, so it acts on the previous cycle's
`FLOW_REQUIRED`: one task cycle of lag, in the safe direction - the hold is released
a cycle late, never engaged a cycle late. `DO_HEATPUMP_RUN` and `DO_HEATPUMP_COOL`
stand for whatever contacts the unit has; a unit with separate heat and cool inputs
takes `HEAT_REQUEST` and `COOL_REQUEST` directly.

**One heat pump per manifold.** `FLOW_REQUIRED` is TRUE for every run of the unit.
A heat pump that serves several manifolds needs it gated per manifold - with
whether that manifold took part in the run - because a manifold with no demand of
its own would otherwise reopen the circuits it last held.

### **`FLOW_REQUIRED`, and why a minimum on-time is not a run-on**

`HEAT_REQUEST` and `COOL_REQUEST` come out of `OSCAT_BUILDING.ACTUATOR_PUMP`, whose
switch-off branch is gated on the minimum on-time:

```
ELSIF pump AND NOT in AND NOT manual AND tx - last_change >= min_ontime THEN
```

`last_change` is when the unit **started**. So the minimum on-time holds the request
up only for whatever is left of the first `tMinOntime`, and on a floor heating cycle
that has been running for an hour that is nothing at all: the demand drops, the
request drops in the same cycle, and a manifold held only by `MIN_ONTIME_ACTIVE`
closes with it. A heat pump told to stop does not stop. It runs its cycle out, and
the water its pump is still moving needs somewhere to go.

`FLOW_REQUIRED` is a `TOF` on `HEAT_REQUEST OR COOL_REQUEST` with
`tFlowHoldAfterStop` as its time: TRUE for the whole run and for the hold after
it. The request is TRUE whenever the actuator runs, and `MIN_ONTIME_ACTIVE` is TRUE
only while it runs, so `FLOW_REQUIRED` covers `MIN_ONTIME_ACTIVE` without condition.
It replaces that signal at the manifold rather than joining it.

**The hold cannot latch the heat pump on.** `FB_HVAC_COLLECTOR_MQTT` builds its
`PUMP` from `THERMOSTAT[]`, never from `VALVE[]`. Circuits re-opened by the hold
never ask for anything, so `PUMP` stays low, no request rises, and the `TOF` runs
out.

If demand returns during the hold, the manifold's `ValveCycleTime` lead starts again
from zero although the valves are already open. With the timings above that is
4 minutes against a 10-minute minimum off-time, which the unit has to wait out
anyway.

### **Direction changes and conflicts**

`MODE` is the committed direction. It changes only between runs: while the unit is
off **and** `FLOW_REQUIRED` has fallen. A run is therefore never cut below its
minimum on-time, and a mode contact driven from `MODE` never switches under a
running unit or while it still moves water.

When the zones turn from one direction to the other while the unit runs:

| Time | What happens |
|:--|:--|
| t0 | The zones now want the other direction. The run in the old direction carries on. |
| t1 = the later of t0 and start + `tMinOntime` | The actuator switches off and the request drops. |
| t1 + `tFlowHoldAfterStop` | `FLOW_REQUIRED` falls; `MODE` changes; `SETTLING` is set. |
| t1 + `tFlowHoldAfterStop` + `tModeChangeLockout` | `SETTLING` clears. |
| t1 + the larger of (`tFlowHoldAfterStop` + `tModeChangeLockout`) and `tMinOfftime` | The request in the new direction rises. |

With the example's 10, 10, 4 and 5 minutes, a change of mind four minutes into a run gives six
more minutes in the old direction, then the new direction ten minutes after that.

- **The old direction finishes its minimum on-time.** Between t0 and t1 the unit
  goes on delivering what it was asked for - warm water, say, into a zone that now
  asks for cooling, since that zone's valve opened at t0. That is the cost of never
  cutting a run below its minimum on-time.
- **After a PLC start or download** `MODE` is `heat` and `SETTLING` is set, and
  the OSCAT actuator counts `tMinOfftime` from its first call. With the wiring above,
  a first heating run is requested at the latest of `tModeChangeLockout`,
  `tMinOfftime` and `ValveCycleTime` after the start. In the cooling season the
  block publishes and drives `heat` until `COOL_IN` rises, about `ValveCycleTime`
  after the start, and only then commits `cool`; the first cooling run is
  requested at the later of `ValveCycleTime` + `tModeChangeLockout` and
  `tMinOfftime`.
- **Conflict.** Heat and cooling wanted at the same time - one zone heating while
  another cools - sets `CONFLICT`, which is the raw state. No run starts on a
  conflict, however short. A run in progress rides out a conflict shorter than
  `ctConflictDebounce` (one minute, a constant of the block), so a zone handing over
  to another a moment late does not stop it; a longer conflict ends the run the way
  any loss of demand does, after its minimum on-time, and `tMinOfftime` follows. The
  trade-off: a conflict that keeps clearing and returning within a minute never
  stops a run. `MODE` stays where it is throughout. Thermostats on one manifold are
  best kept in one direction; the conflict is a safe state, not a way of running.
- **Zone handover.** When one zone stops heating in the same cycle another starts
  cooling, the manifold's `PUMP` never falls, so its `ValveCycleTime` lead does not
  restart for the new zone's valve. If the unit was running, the new request comes
  at least the larger of `tFlowHoldAfterStop` + `tModeChangeLockout` and
  `tMinOfftime` after the handover, which is enough when that is at least
  `ValveCycleTime`. If the unit was standing in its minimum off-time, only
  `tModeChangeLockout` separates the handover from the new request. **Set
  `tModeChangeLockout` to at least the manifold's `ValveCycleTime`** and both cases
  are covered.

### **MQTT publish behavior**

Requires method call `InitMQTT` to enable MQTT capabilities.

| Event                 | Description                         | MQTT payload | QoS                                  | Retain flag                          | Published on startup                 |
| :-------------------- | :---------------------------------- | :----------- | :----------------------------------- | :----------------------------------- | :----------------------------------- |
| **output changes: HEAT_REQUEST OR COOL_REQUEST** | The unit is asked to run in either direction, or stops being asked. | `TRUE/FALSE` | 2 | `TRUE` | yes |
| **output changes: MODE** | A change is detected on output `MODE`. Published to the `/MODE` subtopic. | `heat/cool` | 2 | `TRUE` | yes |

MQTT publish topic is a concatenation of the publish prefix and the function block name.

The Home Assistant discovery config announces one binary sensor for the state topic,
with device class `running` unless `InitMqttDiscovery` is given another. The `/MODE`
topic is published but not announced. The config is offered until the publish queue
takes it: `bInitMqttDiscoveryDone` stays FALSE until then, and the self-wiring
prologue calls `InitMqttDiscovery` again on every cycle.

Each topic is recorded as published only once the publish queue has taken it, and
each owes one publish after a start on its own. A value that cannot be queued yet
(MQTT not wired, or its lane full) is offered again on the next cycle, and one topic
that is refused does not hold the other back.
