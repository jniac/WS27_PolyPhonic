# Workshop Tech’Art 27 — PolyPhonic — Unreal project

## Interaction Relay

This project is a portrait kiosk controlled by two to four phones.
Each phone scans a QR code and joins the same session with an assigned
controller layout.

Before working on phone input, QR display, or OSC Blueprints, read
[the Interaction Relay brief](Docs/UNREAL-AGENT-BRIEF.md).

The Node bridge runs on the same machine as Unreal and forwards phone
events over OSC/UDP to `127.0.0.1:9000` by default. Keep the Unreal
integration in Blueprints using the OSC plugin.

Use `layoutId` and `widgetId` together to route actions. Use `controllerId`
to distinguish phones on the same layout. Clear continuous input for a
controller when it disconnects.

When changing the integration, verify it in Play mode with a phone.
For layout routing changes, test two QR codes with different layouts
and confirm that each phone affects the intended part of the scene.