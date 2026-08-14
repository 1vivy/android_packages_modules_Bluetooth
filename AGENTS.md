# PROJECT KNOWLEDGE BASE
**Project:** android_packages_modules_Bluetooth
**Seeded-at-ref:** crdroid/16.0
**Seeded-at-oid:** 01d58e9e450877fa5cc9779882736de967f7a950
**Seeded-at-date:** 2026-08-14
**Generated-policy-sha256:** 831fceec497e89cad3d18f57f71d7d9fbc2bf2498062efbc079821f326bd17f0

## UPSTREAM DISTILLATION

### Scope and ownership

This is the updatable Fluoride Bluetooth stack: framework API implementation, privileged app/services, native stack, audio integration, profiles, flags, tests, and the `com.android.bt` APEX. The Bluetooth controller HAL remains the transport boundary; vendor-specific HCI behavior must stay behind typed dispatcher/callback surfaces rather than leak opcodes into product APIs.

### Module map

- [CURRENT_PATH] `apex/Android.bp` packages `com.android.bt` and its boot/system-server classpath fragments.
- [CURRENT_PATH] `android/app/` contains the privileged Bluetooth app, JNI bridge, profile services, `AdapterService`, and `BluetoothHciVendorSpecificDispatcher`.
- [CURRENT_PATH] `service/` contains system-server-facing Bluetooth service code and Robolectric tests.
- [CURRENT_PATH] `framework/` owns framework-side Bluetooth implementation and API tests; [CURRENT_PATH] `android/app/aidl/` carries binder contracts.
- [CURRENT_PATH] `system/` is the native Fluoride stack, profiles, HCI, GD, Rust, packet, metrics, and audio-HAL integration.
- [CURRENT_PATH] `offload/` owns hardware offload integration, including LE Audio.
- [CURRENT_PATH] `flags/` defines aconfig declarations, including LE ranging and profile feature gates.
- [CURRENT_PATH] `android/app/tests/`, [CURRENT_PATH] `framework/tests/`, [CURRENT_PATH] `service/tests/`, and [CURRENT_PATH] `system/test/` are the nearest behavioral test homes.

### Extension boundaries

Prefer public Android Bluetooth APIs or a typed Lineage/crDroid extension with a non-Oplus backend. Keep vendor HCI opcodes in `BluetoothHciVendorSpecificDispatcher` or the native HAL boundary and report unsupported capabilities honestly. Profile state belongs to its profile service; `AdapterService` coordinates lifecycle but should not become a second profile owner. New flags require source, generated API, build, and test agreement.

### Build and verification

- [CURRENT_COMMAND] `m com.android.bt` builds the Bluetooth APEX in a configured Android tree.
- [CURRENT_COMMAND] `m BluetoothJavaUnitTests FrameworkBluetoothTests ServiceBluetoothTests` builds the principal Java test suites.
- [CURRENT_PATH] `TEST_MAPPING` is the authoritative presubmit/postsubmit target inventory.
- [CURRENT_PATH] `PREUPLOAD.cfg` defines formatting, lint, checkstyle, and commit-message hooks across Java, Kotlin, C/C++, Rust, Python, and Blueprint.
- [CURRENT_PATH] `README.md` documents the separate Linux/Floss host-build workflow; it is not Android integration proof.

This module does not own device sepolicy. APEX/service or HAL policy changes join in their platform/product owners. Verify binder lifecycle, user/profile transitions, controller death, feature-flag states, native tests, APEX composition, and real controller behavior without sleeps.

### Commit conventions

Use subsystem-scoped imperative subjects (`leaudio: ...`, `btif: ...`, `Bluetooth: ...`) and preserve required Bug/Change-Id metadata. Keep generated API/flag updates paired with source and isolate broad formatting or translation changes.

## OUR DELTAS

None at seed. Later entries must name topic commit OIDs and must not rewrite upstream truth.
