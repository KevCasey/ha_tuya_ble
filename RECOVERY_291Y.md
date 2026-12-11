# Tuya 291Y recovery candidate — 2.11.0-kevcasey.rc1

Status: consolidated recovery candidate, not a certified byte-for-byte live installation backup. Do not merge this branch into main or deploy automatically.

## Provenance
- Upstream 2.11.0: 456ed84b9300e8d0c6dc5de1354fde8e76fec6cb.
- Reliability branch: development/291y-reliability (retains separate development history).
- Revised descriptor and regression test: feature/291y-device-support at 211e133cafc6905413c4ff23f1d5fdaab607a1b9.
- Previously uploaded Dec 8 production Python source copies were compared to the reliability branch: binary_sensor.py text matches; coordinator.py differs only in formatting of the disconnect handler (trailing spaces and multiline formatting of the conditional delay).
- Prior installation record: revised descriptor was installed on 2.11.0 without replacing the two reliability-patched Python files. A current live filesystem comparison is still required for exact certification.

## Recovery files (Git blob IDs)
| File relative to custom_components/tuya_ble | Blob |
| --- | --- |
| binary_sensor.py | 69f5dd1b04cc05e3f5a2ba2faadf446799c8a2d1 |
| coordinator.py | 867ca47160219332ae1b430e525306475b003b76 |
| device_descriptors/jtmspro_jc9nsr2y.yaml | e5fb384a2337e3f727a4907ffc0a5efadcfd413a |

## Recovery procedure
1. Preserve a full HA backup and the current integration directory separately before changing anything. Keep these backups private.
2. Verify the installed Tuya BLE integration version. These three replacement files are intended for the 2.11.0 base only; do not overlay them on an arbitrary newer release.
3. Obtain the files from a pinned commit of this branch, not a moving branch URL. For a clean installation use the entire custom_components/tuya_ble directory from that pinned commit.
4. Restore the integration only during an authorized maintenance window, with physical access to the lock. Check configuration, restart Core, verify availability, physical lock/unlock and recovery behavior. Roll back using the private backup if necessary.
5. The MB-Lock helper and startup recovery automation are HA configuration outside this repository; preserve them through the private HA backup. No credentials, private device identifiers, or personal automation configuration belong in this public repository.

## Validation
The compatibility branch passed seven CI workflows; those results do not certify this combined candidate. Prior physical tests used the original descriptor; the revised descriptor was observed at startup but command/enum writes were not independently repeated. The live installation is unchanged. Do not treat DP47 cached motor state as proof of physical bolt position. Keep compatibility contribution separate from the reliability experiment.
