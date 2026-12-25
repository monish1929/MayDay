[![MayDay — Offline disaster response. A phone relays an SOS between two villages.](Docs/assets/mayday.png)](Docs/assets/mayday.png)

**MayDay** is an Android prototype for disaster response in rural India. When mobile networks go down, nearby phones can exchange signed messages over Bluetooth Low Energy (BLE). Volunteers use the records on their phone to decide which rescue requests to prioritise and where to check supplies.

> **Controlled testing only.** MayDay does not contact emergency services. The Rescue and Report forms cannot save or send requests. Use synthetic data because relay phones can read messages and locations.

[![Flutter](Docs/assets/flutter.svg)](pubspec.yaml)
[![BLE](Docs/assets/ble.svg)](lib/mesh/ble_mesh_transport.dart)
[![SQLite](Docs/assets/sqlite.svg)](lib/data/database/claim_repository.dart)
[![MapLibre](Docs/assets/map.svg)](lib/ui/map/offline_map_manager.dart)

[Volunteer queue](#volunteer-queue) · [Offline relay](#offline-relay) · [Run locally](#run-locally) · [Team](#team)

## Volunteer queue

The queue updates as records change on the phone. Both screens below use synthetic records.

### Distinguish rescue requests at the same location

Two households can share the same coordinates. Separate IDs let volunteers track each request independently, including one made on someone else’s behalf.

[![Volunteer Ops shows two unconfirmed requests at identical coordinates with different IDs, one self-reported and one raised by another person.](Docs/assets/queue-view.png)](Docs/assets/queue-view.png)

<details>
<summary><strong>Check available supplies</strong></summary>

### Compare pledges with reported claims

The Resources tab shows 50 units pledged and 10 claimed. The balance of 40 reflects local reports. Volunteers can use it to decide where to verify stock.

[![Food and water in Volunteer Ops with pledged, claimed and available quantities.](Docs/assets/resources-view.png)](Docs/assets/resources-view.png)

Low-stock feedback stays on the reporting phone.

</details>

## Offline relay

**What enters the queue?** With the mesh running, the [Contribute form](lib/ui/forms/contribute_form_sheet.dart) can submit a supply pledge for signing and relay. The [Rescue](lib/ui/forms/rescue_form_sheet.dart) and [Report](lib/ui/forms/report_form_sheet.dart) forms pass unsigned records directly to the [SQLite repository](lib/data/database/claim_repository.dart), which rejects them. The [SOS service](lib/flows/rescue/sos_origination.dart) signs requests independently of those forms.

1. **Identify the record.** An [SOS ID](lib/data/identity/sos_identity.dart) combines the originating device’s identity with a sequence number. [Hazards and supplies](lib/data/identity/report_identity.dart) use the record type and a geographic grid cell, so reports of the same type in one cell share an ID.
2. **Send to nearby phones.** The [mesh node](lib/mesh/mesh_node.dart) signs a CBOR message with the device’s Ed25519 key and queues it for BLE transmission. A hop limit bounds forwarding. A queue entry confirms local submission only.
3. **Check the evidence.** The [receiver](lib/mesh/receive_pipeline.dart) checks signatures and filters duplicates. The [trust engine](lib/data/trust_engine.dart) distinguishes independent observations from relays. Five phones forwarding one flood report count as one observation.

Volunteers can prioritise an unconfirmed SOS. The request has no automatic expiry, and scanning a QR code alone does not close it.

## Run locally

Use [Flutter 3.44 or later with Dart 3.12.2 or later in the 3.x series](pubspec.lock), the Android SDK and JDK 17. The automated tests run without Bluetooth hardware.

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

The [test](test/flows/sos_origination_test.dart) creates two requests on the same street through the SOS service. Resolving one leaves the other active. The [volunteer screen test](test/ui/volunteer_ops_reactive_test.dart) checks that changes appear in the queue.

### Test a relay on two phones

Use two Android 12+ phones that support BLE scanning and advertising. Run `flutter devices`, then `flutter run -d <device-id>` in a separate terminal for each phone. Grant nearby-device access. Submit a synthetic supply pledge on one phone and check the other phone’s Resources tab for receipt.

- **Location.** MapLibre uses bundled placeholder tiles. If location lookup fails, the app can substitute fixed Bengaluru coordinates.
- **Access.** Selecting Volunteer opens the tools without verifying credentials. The app stores the signing seed in plaintext in local preferences.

## Team

[Rohit7606](https://github.com/Rohit7606), [Amrithaa-M](https://github.com/Amrithaa-M) and [monish1929](https://github.com/monish1929) contribute to [MayDay](https://github.com/monish1929/MayDay/graphs/contributors).
