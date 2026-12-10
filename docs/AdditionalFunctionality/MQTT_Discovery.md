## **MQTT discovery**
Several home automation systems -like Home Assistant- support [MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery). Leveraging this functionality in the PLC programming will automatically provision devices in the supported home automation system.

----------------------------

:information_source: Function blocks supporting MQTT discovery are marked with a ![MQTT Discovery](https://img.shields.io/badge/MQTT%20Discovery-brightgreen) badge on their documentation page.

----------------------------

Supported function blocks have an `InitMqttDiscovery` method. The method needs an [FB_PLC_MQTT_DISCOVERY_DEVICE](../FunctionBlocks/FB_PLC_MQTT_DISCOVERY_DEVICE.md) instance to work.

A discovery config goes out through the same publish queue as everything else, and at
startup a queue lane can be full. Every block counts an entity as announced only
once its config has been taken by the queue: until then `bInitMqttDiscoveryDone`
stays FALSE and the config is offered again on the next call. A self-wired block
(one with a `FriendlyName`) makes that call every cycle on its own; a block whose
`InitMqttDiscovery` is called explicitly needs its caller to repeat the call until
the flag is set, which costs nothing once it is.

A block that announces several entities marks each one as its config is taken, and
sets `bInitMqttDiscoveryDone` only when all of them have been. A retry offers only
the configs still missing, so a nearly full lane is not refilled with copies of the
ones that already went through. A discovery device's own Availability and Log
entities are retried the same way, and so is the refreshed device description that
`SendDeviceUpdate` publishes.

Every `Create*Entity` method of the discovery device returns `TRUE` once its config is
settled, and `FALSE` when it should be offered again. Settled means queued - or found
unbuildable: a config whose JSON comes out empty, fails the root strip or is truncated
would come out the same way every time, so it is logged once per announcement on the
device's Log entity, counted in the device's `DiscoveryBuildFailures`, and not offered
again, and the rest of the block's entities can still complete. A config is only built
once its lane has room for it and its log line (`HasRoomOn`), so a lane that is full
at startup costs a cheap check per retry rather than a JSON build.

A block of your own does the same: set `bInitMqttDiscoveryDone` from the
`Create*Entity` results, keep one flag per config if it announces several, and call
`InitMqttDiscovery` every cycle until the flag is set. A discovery device that
overrides `initBaseDevice` or a `Create*Entity` method must declare it `: BOOL` and
return the result.

![MqttDiscoveryGif](../_img/MqttDiscovery.gif)


### JSON library configuration
In order to support MQTT discovery the 'PRO_JSON' library is used to generate the required JSON objects.
This library is configuration sensitive. Amongst others, it requires the projectName in its variables to function correctly:

![PRO_JSON lib config](../_img/json_pro_libConfig.jpg)  