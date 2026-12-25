[![MayDay — Offline disaster response. A proposed SOS relay between villages through a nearby phone.](Docs/assets/mayday.png)](Docs/assets/mayday.png)

**MayDay** is an Android prototype for communities in rural India when mobile networks go down. Nearby phones can pass signed messages over Bluetooth Low Energy (BLE). Volunteers use a local queue to review requests for help, hazards and supplies.

> **For controlled testing only.** The Rescue and Report forms currently fail to save submissions. MayDay cannot guarantee delivery or contact emergency services. Use synthetic data only. Relays can read message contents, including locations.

[![Flutter](Docs/assets/flutter.svg)](pubspec.yaml)
[![BLE](Docs/assets/ble.svg)](lib/mesh/ble_mesh_transport.dart)
[![SQLite](Docs/assets/sqlite.svg)](lib/data/database/claim_repository.dart)
[![MapLibre](Docs/assets/map.svg)](lib/ui/map/offline_map_manager.dart)

[Volunteer view](#volunteer-view) · [Message flow](#message-flow) · [Current limits](#current-limits) · [Run locally](#run-locally)

## Volunteer view

These Flutter screens show synthetic records loaded into the local database. The tabs update as records change.

### Review nearby rescue requests

Two households at the same location can need separate rescues. Each request keeps its own ID, including an SOS raised on someone else’s behalf.

[![Volunteer Ops lists a self-raised SOS and a proxy SOS at identical coordinates, each with its own ID and unconfirmed status.](Docs/assets/queue-view.png)](Docs/assets/queue-view.png)

<details>
<summary><strong>Check available supplies</strong></summary>

### Compare pledges with reported claims

The Resources tab groups supplies by category. Volunteers can compare pledged and claimed quantities before deciding which stock reports need a fresh check.

[![Food and water example in Volunteer Ops showing 50 pledged, 10 claimed and 40 available in the local record.](Docs/assets/resources-view.png)](Docs/assets/resources-view.png)

</details>

## Message flow

1. **Identify the request.** An [SOS](lib/data/identity/sos_identity.dart) gets an ID from the originating device and a sequence number. [Hazards and supplies](lib/data/identity/report_identity.dart) use the claim type and a geographic area so nearby matching reports can merge.
2. **Sign and relay.** The [mesh node](lib/mesh/mesh_node.dart) signs a compact CBOR message and queues it for nearby phones. The [receive pipeline](lib/mesh/receive_pipeline.dart) checks signatures and duplicates. A hop limit bounds forwarding.
3. **Update the local view.** [SQLite](lib/data/database/claim_repository.dart) stores active records. The map and volunteer queue subscribe to changes. MapLibre reads bundled tiles through a service accessible only on the phone.

**Why a relay doesn't count as a witness.** If five phones forward one flood report, that still represents one observation. The [trust engine](lib/data/trust_engine.dart) tracks corroboration separately from dispatch priority. A volunteer can prioritise a request while its status remains unconfirmed. An SOS has no automatic expiry.

## Current limits

- **Rescue and Report.** The forms pass unsigned records to storage, which rejects them. The [signed SOS flow](lib/flows/rescue/sos_origination.dart) works in isolated tests but still needs to be connected to the form.
- **Location and coverage.** A failed location lookup can substitute a fixed Bengaluru coordinate. The bundled map uses placeholder tiles. BLE is the implemented transport. Wi-Fi Direct remains a design goal.
- **Volunteer actions.** Selecting Volunteer opens the interface without verifying credentials. Device keys use provisional storage. The QR display and scanner do not yet complete a rescue together.
- **Supplies.** A running mesh node can sign and queue a pledge. Low-stock feedback stays local. The displayed balance reflects the records on that phone, so actual stock may differ.

## Run locally

Use [Flutter 3.44 or newer with Dart 3.12.2 or newer in the 3.x series](pubspec.lock), the Android SDK and JDK 17. Start with the automated tests. They require no Bluetooth devices.

```sh
git clone https://github.com/monish1929/MayDay.git
cd MayDay
flutter doctor
flutter pub get --enforce-lockfile
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
```

For a focused check, run `flutter test test/flows/sos_origination_test.dart`. The suite checks that nearby SOS requests stay distinct. The [volunteer UI test](test/ui/volunteer_ops_reactive_test.dart) exercises updates using signed fixtures.

For a controlled radio test, use two physical Android 12+ phones that support BLE scanning and advertising. List devices with `flutter devices`, then run `flutter run -d <device-id>` in a separate terminal for each phone. Grant nearby-device access for BLE. Location is used for map placement and the scanner uses the camera. A successful build or a queued message alone cannot establish receipt on a second device.

## Team and design

[Project brief](Docs/MAYDAY_PROJECT_CONTEXT.md) · [Claim schema](Docs/CLAIM_SCHEMA.md) · [Contributors](https://github.com/monish1929/MayDay/graphs/contributors)

[Rohit7606](https://github.com/Rohit7606), [Amrithaa-M](https://github.com/Amrithaa-M) and [monish1929](https://github.com/monish1929) work across transport, data and the mobile interface. The design documents include planned capabilities beyond the current build.
