# Interaction Relay integration for Unreal agents

Workshop Tech’Art 27 uses a portrait Unreal kiosk with up to four phones as
controllers. Each phone scans a QR code and opens a web controller for the
same room. Different QR codes can assign different layouts and controls.

## Architecture

The phone sends widget events over WebSocket to the Node relay. A Node
bridge running on the Unreal machine creates the room, publishes its
layouts, and forwards controller events to Unreal over OSC/UDP. Use the
Unreal OSC plugin and Blueprints for the receiver. The bridge handles the
WebSocket connection and serves the QR images.

## Start the bridge

From the Interaction Relay repository on the Unreal machine, run
`pnpm install` once with Node.js 24, then start the bridge:

```sh
pnpm osc --relay wss://apps.josephm.fr/interaction-relay/ws --verbose
```

This creates a room with an automatically generated UUID and publishes a
demo layout named `default`. For custom controllers, export JSON from
`/layouts` in the mobile dev app (`pnpm dev:mobile`) and append
`--room A7K --layout a=./a.json --layout b=./b.json`. Use a free room code
when running several projects against the same relay.

Once the relay acknowledges the layouts, the bridge logs the phone URLs
and serves the PNGs at `http://127.0.0.1:9010/qr/<layoutId>.png`.
The default layout also has the alias `/qr.png`. In UMG, use
**Download Image**, then **Set Brush from Texture Dynamic** on success.
The PNG endpoint is local to Unreal. The QR itself encodes the phone's
controller URL with the room and layout.

## Receive OSC in Blueprints

Enable the OSC plugin. Create an OSC server on `127.0.0.1:9000` (UDP)
with **Create OSC Server**, retain its reference, bind
**On OSC Message Received**, and start listening. Match the address and
read the arguments in order.

| Address | Arguments in wire order |
| --- | --- |
| `/relay/connected` | `controllerId` (string), `layoutId` (string) |
| `/relay/disconnected` | `controllerId` (string), `layoutId` (string) |
| `/relay/tap` | `controllerId` (string), `widgetId` (string), `layoutId` (string) |
| `/relay/move` | `controllerId` (string), `widgetId` (string), `x` and `y` (float32, 0 to 1), `layoutId` (string) |
| `/relay/joystick` | `controllerId` (string), `widgetId` (string), `x` and `y` (float32, −1 to 1), `layoutId` (string) |
| `/relay/color` | `controllerId` (string), `widgetId` (string), `h`, `s`, and `v` (float32, 0 to 1), `layoutId` (string) |

Use `layoutId` and `widgetId` together to route actions. Use
`controllerId` to distinguish phones on the same layout. For continuous
movement, store the latest joystick vector and apply it each tick. The
joystick sends zero on release, and Unreal should clear stored input on
disconnect. Joystick X is positive to the right and Y is positive down.

## Verify the full path

Scan the QR with a phone, check that the Blueprint receives
`/relay/connected`, then use a widget and verify its event and scene
effect. Repeat with a second layout to verify routing. With `--verbose`,
the bridge logs WebSocket input and outgoing OSC datagrams. An `OSC →`
line confirms the bridge sent a datagram. Check reception in Unreal
with **On OSC Message Received**.

For local operation, start the relay with `pnpm dev` and the mobile app
with `pnpm dev:mobile`. Pass phone-reachable LAN URLs to the bridge
with `--relay` and `--mobile-url`. The bridge's OSC destination can
stay on loopback when it runs on the Unreal machine.

See the [README](README.md) for deployment and CLI options and
[osc-bridge.ts](apps/server/src/osc-bridge.ts) for the wire contract.
