## HVAC Getting Started

### **General**

This guide aims to get you acquainted with the principles applied in the HVAC function blocks and how they are designed to work together. An implementation of scenario C can be found in the project under program `PRG_HVAC`. 

### **Scenario A: Floor heating**

This scenario assumes a single floor heating system with one thermostat and one pump. To control this system the following logical components are required:
- a thermostat that measures the temperature in the room and allows setting the desired temperature.
- a pump that controls the flow of water through the floor heating circuit.
- a heat source that produces warm water when the pump is on.

<img src="../_img/HVAC_Getting_Started_Guide-ScenarioA.svg" width="1000">


### **Scenario B: 2 Floor heating circuits**

Building upon scenario A, consider a scenario where there is not one floor heating circuit but two. In a real life situation this could for example be the floor heating on the first floor and the floor heating on the second floor, each with its own thermostat.

<img src="../_img/HVAC_Getting_Started_Guide-ScenarioB.svg" width="1000">

### **Scenario C: 1 Floor heating circuit and 2 radiators on the same collector**

Not all buildings leverage floor heating in every single room. In many setups radiators are used to heat multiple rooms in a building. This scenario covers such an example and assumes a thermostat in every room heated by a radiator:

---

:information_source: Due to the lack of PID logic in the function blocks the target temperature will always overshoot. This is only the case for radiators and not floor heating as they generate heat much faster.

---

<img src="../_img/HVAC_Getting_Started_Guide-ScenarioC.svg" width="1000">

### **Scenario D: heat pump with its own pump, on a manifold**

A heat pump usually runs its own circulation pump, so there is no pump on the manifold: the heat pump pushes the water through whichever circuits are open. This scenario assumes two zones on one manifold, each with a thermostat that can heat and cool (`HasCooling`), and one heat pump:
- a thermostat per zone. `OUT` or `COOL` opens the zone's circuit, because the water has to reach the room whichever way it is being conditioned.
- a collector that opens the valves and, once they have had `ValveCycleTime` to open, raises `PUMP`. Here `PUMP` drives no pump: it is only the permission to ask the heat pump for anything.
- a heat pump block that takes `PUMP` together with the zones' direction as `HEAT_IN` and `COOL_IN`, and drives the unit with `HEAT_REQUEST`, `COOL_REQUEST` and `MODE`.
- `FLOW_REQUIRED` back to the collector's `PUMP_FLOW_REQUIRED`, which keeps the circuits that were flowing open while the heat pump runs its cycle out after it is told to stop.

The valves open `ValveCycleTime` before the heat pump is asked for anything, and stay open `tFlowHoldAfterStop` after the request drops. The exception is a handover within one direction - one zone stops in the same cycle another starts - where the collector's `PUMP` never falls and the new zone's valve gets no lead, as in Scenarios B and C. The lead is the collector's `ValveCycleTime`; the hold needs `PUMP_FLOW_REQUIRED` wired from `FLOW_REQUIRED`, and `HEAT_IN` and `COOL_IN` taken from `PUMP`. Both are the caller's wiring; [FB_HVAC_HEATPUMP_MQTT](../FunctionBlocks/FB_HVAC_HEATPUMP_MQTT.md) has it as code.

The heat pump changes direction only between runs: a run in the old direction finishes its minimum on-time, the circuits are held for `tFlowHoldAfterStop`, then `MODE` changes and `tModeChangeLockout` passes before the new direction is requested. The block's page has the timeline.

<img src="../_img/HVAC_Getting_Started_Guide-ScenarioD.svg" width="1000">

### **Getting the timings right**

The timings that shape the chain are set where each block is declared. Some of
them interact, which is easy to miss because each one looks self-contained where
it is written:

| Timing | Where | What it does |
|:--|:--|:--|
| `ValveCycleTime` | `FB_HVAC_COLLECTOR_MQTT` `FB_init` | Holds the pump off after heat is first requested, so a valve can open before there is flow. |
| `MIN_ONTIME` / `MIN_OFFTIME` | `FB_HVAC_PUMP_MQTT` `FB_init` | Minimum run and minimum pause, so the pump cannot short-cycle. |
| `MIN_ONTIME` / `MIN_OFFTIME` | `FB_HVAC_BURNER_MQTT` `FB_init` | The same, for the heat source. |
| `tMinOntime` / `tMinOfftime` | `FB_HVAC_HEATPUMP_MQTT` `FB_init` | The same, for a heat pump. |
| `tModeChangeLockout` | `FB_HVAC_HEATPUMP_MQTT` `FB_init` | No run starts for this long after the heat pump's direction changes, or after a PLC start or download. Make it at least the collector's `ValveCycleTime`: when one zone stops heating in the same cycle another starts cooling, the collector's `PUMP` never falls, and the lockout may be all that separates the new zone's valve opening from the new request. |
| `tFlowHoldAfterStop` | `FB_HVAC_HEATPUMP_MQTT` `FB_init` | How long the heat pump's circuits stay open after it is told to stop, while it runs its cycle out. Its direction cannot change until this has passed. |

**The pump's minimum on-time outlives the demand that started it.** Once the pump
is running it keeps running until `MIN_ONTIME` has elapsed, however quickly the
thermostat is satisfied. So on a collector, whatever closes the valves has to wait
for the pump rather than for the thermostat — otherwise the pump spends the rest of
its minimum on-time pushing against a manifold that is closing.

The approach is to wire it, not to tune it:

```ST
fbPump2Collector.PUMP_MIN_ONTIME_ACTIVE := fbPump2.MIN_ONTIME_ACTIVE;
```

Scenario A has no valve at all — the thermostat drives the pump directly — so it is
not exposed to this. Scenario B and Scenario C are.

:bulb: On real hardware, a differential bypass on the manifold is the belt to this
braces: it gives the pump a path no matter what the control logic believes.

**A heat pump needs the circuits held past its minimum on-time.** That minimum
on-time is measured from when the heat pump started, so after a long run it has
already passed, and the request drops the moment the zones are satisfied. The heat
pump then runs its cycle out, still moving water, which is what Scenario D's
`FLOW_REQUIRED` is for. Wire it to the manifold:

```ST
fbManifold.PUMP_FLOW_REQUIRED := fbHeatpump1.FLOW_REQUIRED;
```

`FLOW_REQUIRED` is TRUE for the whole run and the hold after it, so it covers the
heat pump's minimum on-time too, and `PUMP_MIN_ONTIME_ACTIVE` stays unwired on that
manifold. It is TRUE for every run of the heat pump, so one heat pump serving several
manifolds needs it gated per manifold.
