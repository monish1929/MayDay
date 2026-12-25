[![MayDay — Offline disaster response. A red thread connects homes across a rural Indian valley.](Docs/assets/mayday.png)](Docs/assets/mayday.png)

**Two households can share a map pin and still need separate rescues.** MayDay gives each SOS its own identity, so resolving one request leaves the other active.

MayDay is an Android disaster-response prototype designed for rural India. When mobile networks become unavailable, nearby phones can exchange signed messages over Bluetooth Low Energy, helping volunteers track rescue requests, assess reported hazards and coordinate supplies using locally available information.

> **Prototype for controlled testing.** MayDay cannot contact emergency services. The Rescue and Report forms currently cannot save or transmit requests. Use synthetic data because relay devices can read message contents and locations.

[![Flutter](Docs/assets/flutter.svg)](pubspec.yaml) [![BLE](Docs/assets/ble.svg)](lib/mesh/ble_mesh_transport.dart) [![SQLite](Docs/assets/sqlite.svg)](lib/data/database/claim_repository.dart) [![MapLibre](Docs/assets/map.svg)](lib/ui/map/offline_map_manager.dart)

[Inside MayDay](#inside-mayday) · [Offline communication](#how-offline-communication-works) · [Getting started](#getting-started) · [Limitations](#prototype-limitations) · [Team](#team)

## Inside MayDay

### Managing independent rescue requests

One resident asks for help and a neighbour raises an SOS for another household at the same coordinates. Grouping by location alone would hide a second rescue. The volunteer queue keeps both requests visible under separate IDs.

[![Volunteer Ops shows a self-raised SOS and a proxy SOS with identical coordinates, distinct IDs and unconfirmed status.](Docs/assets/queue-view.png)](Docs/assets/queue-view.png)

An unconfirmed SOS can take priority. It never expires automatically, and scanning a QR code alone does not resolve it.

### Coordinating supplies

**50 units pledged − 10 units claimed = 40 units reported available.** A volunteer can use that balance to decide where to check for food and water before directing a household there.

[![Resources shows a local food and water pledge with 50 units pledged, 10 claimed and 40 available.](Docs/assets/resources-view.png)](Docs/assets/resources-view.png)

Check stock in person. Low-stock feedback stays on the reporting phone.

*Both examples use synthetic data.*

## How offline communication works

A volunteer pledges food through Contribute. A nearby phone can pick up the pledge and pass it to another volunteer beyond the first phone’s Bluetooth range.

[![A phone signs and queues a pledge. A relay checks and stores it before forwarding the same message ID. The receiver checks the message and updates the local volunteer view.](Docs/assets/relay.svg)](Docs/assets/relay.svg)

1. **Identify the record.** Supply and hazard reports use the record type and a geographic grid cell to generate an ID. An SOS instead pairs the device ID with a sequence number, so two requests from one phone stay distinct.
2. **Sign and queue.** MayDay encodes the record in CBOR, signs the message with Ed25519 and queues it for Bluetooth Low Energy (BLE) transmission. A queued pledge is waiting to be sent. Sending it does not guarantee receipt.
3. **Receive and forward.** Each receiver skips message IDs it has seen, verifies the signature and reduces the remaining hop count. It processes the record locally before forwarding it with the same message ID. At zero hops it can keep the record but cannot relay it further.
4. **Weigh the evidence.** A matching report signed independently by another device can change the trust assessment. The volunteer queue reflects changes to records stored in SQLite.

**Five phones forwarding the same flood report still represent one observation.** Counting each relay as a witness would make a widely shared warning look more reliable. Corroborating an SOS and resolving it are separate actions.

## Getting started

Use Flutter 3.44 or later with Dart 3.12.2 or later in the 3.x series, JDK 17 and the Android SDK platform selected by Flutter (API 36 in the tested toolchain). The automated tests run without Bluetooth hardware.

```sh
git clone https://github.com/monish1929/MayDay.git
cd MayDay
flutter doctor
flutter pub get --enforce-lockfile
flutter analyze --no-pub
flutter test --no-pub
flutter build apk --debug --no-pub
```

### Verify independent rescue requests

```sh
flutter test test/flows/sos_origination_test.dart --plain-name "resolving one leaves the other untouched"
```

The test raises two requests on the same street through the SOS service. It marks one as resolved and checks that the other remains active.

### Try a supply pledge on two phones

1. Use two Android 12+ phones that support BLE scanning and advertising. Run `flutter devices`, then `flutter run -d <device-id>` in a separate terminal for each phone.
2. Select Volunteer on both phones, grant nearby-device permissions and keep the phones within Bluetooth range.
3. With the mesh active, open Contribute on the first phone and pledge a synthetic quantity of food and water. Check Volunteer Ops → Resources on the second phone for that quantity. An entry on the first phone alone cannot confirm delivery.

## Prototype limitations

- **Submissions.** Rescue and Report submit unsigned records that the database rejects. The separate SOS service can sign requests, and Contribute can sign pledges while the mesh is active. MayDay has no emergency-service connection.
- **Privacy and access.** A signature verifies the signed data against a device key. It does not identify the person holding the phone. Relay phones can read the contents and locations. Selecting Volunteer requires no credential check, and the signing seed is stored in plaintext in local preferences.
- **Location.** MapLibre uses placeholder tiles. A failed location lookup can substitute fixed coordinates in Bengaluru.

## Team

[Rohit7606](https://github.com/Rohit7606) · [Amrithaa-M](https://github.com/Amrithaa-M) · [monish1929](https://github.com/monish1929)
