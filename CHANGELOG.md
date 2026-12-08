# Changelog

## ESPMeshMesh 1.8.0

- ESPHome 2026.11 OTA UDP data phase over the mesh: `ota: platform: esphome` offers UDP and runs it on a MeshMesh datagram socket on mesh port 0xA7 (multipath). Needs espmeshmesh 1.8.0 on the coordinator and meshmeshgo 1.6.0. The TCP handshake still uses connectpath; TCP-only uploads keep working (meshmeshgo `OtaUdpMode: off`, or espota2 staying on TCP).
- MeshMesh sockets: datagram `recvfrom` / `sendto`.
- Removed the deprecated `meshmesh_ota` component (mesh port 0xA5). Use `ota: platform: esphome`.
- Library ESPMeshMesh 1.8.0.
