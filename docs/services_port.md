# Services ports

## Ping

- port = 0xA4

## Meshmesh OTA (removed)

- port = 0xA5, used by the old `meshmesh_ota` component, removed with ESPMeshMesh 1.8.0. Do not reuse.

## Meshmesh Direct

- port = 0xA6

## ESPHome OTA UDP data phase

- port = 0xA7 (multipath). The device's `ota: platform: esphome` binds it during an upload; the coordinator forwards it to the host as `CMD_MULTIPATH_RECV` (0x77) and meshmeshgo >= 1.6 relays it to espota2.
