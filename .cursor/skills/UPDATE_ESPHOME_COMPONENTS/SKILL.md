---
name: esphome-compatibility
description: Procedure update all EspHome overridden components to a specific EspHome revision for compatibility with newer EspHome versions
---

# EspHome compatibility update

Detailed instructions for the agent.

## When to use 

- Use this skill when user ask to update overridden EspHome components to a specific EspHome version
- This skill describe the full procedure to update the component
- The overridden components to update are (socket, network, esphome/ota and audio)

# Procedure to update 

## Procedure

Update an EspHome overridden component (network, esphome/ota , socket) is done by
coping the original EspHome component sources (also the python part) and re-apply to 
the sources the changes done to make the MeshMesh network work.

If there is a breaking change and is not possible to apply the patch we need to stop the
update process and handle it by hand.

Every component must be committed separately with a message like "component X ported to esphome 2026.Z", 
the push is done after a human review.

Follow specific instructions for every component:

1. In the **network** and the **esphome/ota** components for instance all MeshMesh changes are 
contained inside a #ifdef USE_MESH_MESH block.

2. In the **socket** component all MeshMesh changes are handle by #ifdef USE_SOCKET_IMPL_MESHMESH_ESP32 
or #ifdef USE_SOCKET_IMPL_MESHMESH_ESP8266 plus the specific meshmesh_socket_impl.* files.


## esphome/ota MeshMesh markers

When re-applying patches after copying upstream `esphome/components/esphome/ota/`:

1. Search the override for `MESHMESH:` — every intentional delta is tagged.
2. Keep upstream code in `#else` branches next to `#ifdef USE_MESH_MESH` so a
   three-way merge against a new ESPHome tag stays obvious.
3. Critical: blocking I/O (`readall_`, `writeall_` success path, data-read
   `EWOULDBLOCK`) must call `yield_and_feed_watchdog_()` under MeshMesh, not
   bare `App.feed_wdt()`. Omitting that causes `receiving features response: timed out`.
4. `yield_and_feed_watchdog_()` itself must call `meshmesh->loop()` (+ ESP8266 `delay(5)`).

## Notes from the 2026.9.0 -> 2026.11.1 migration

- A 3-way merge per file is the fastest way to re-apply MeshMesh deltas:
  `git merge-file <override> <upstream@old> <upstream@new>` (upstream tags from a
  local esphome/esphome clone). New upstream files are copied in as-is; only
  conflicts need hand work. When upstream refactors a function heavily (e.g.
  esphome/ota in 2026.10), copy the new upstream file and re-apply the
  `MESHMESH:` patches instead.
- socket `FILTER_SOURCE_FILES` now uses `filter_source_files_from_defines`;
  `meshmesh_socket_impl.cpp` is kept with a tuple of both MeshMesh defines.
- socket.h (2026.11+): `UDPSocket` / `UDPSendSocket` aliases map to
  `MeshMeshSocketImpl` in the MeshMesh branch.
- socket.cpp (2026.11+): `join_multicast_group()` returns false (EOPNOTSUPP) on
  `USE_SOCKET_IMPL_MESHMESH_ESP8266` (no ip_mreq in ESP8266 lwIP).
- esphome/ota (2026.11+, ESPMeshMesh 1.8.0+): `ota_esphome.h` keeps `ESPHOME_OTA_UDP`
  and undefines `ESPHOME_OTA_UDP_LWIP` under `USE_MESH_MESH`, so the UDP data phase
  runs the socket-polling path on a MeshMesh datagram socket (mesh port 0xA7,
  relayed by meshmeshgo >= 1.6 over multipath). Re-apply every `MESHMESH:` patch in
  `ota_esphome_udp.cpp` (heap receive slot + accept by token in `udp_poll_`, bind 0xA7
  in `udp_open_`, mesh pump in `udp_start_`, 1232 B datagram, IPv4-only ack address,
  `IPPROTO_UDP` → 0) and in `ota_esphome.h` (`UDP_WINDOW` 2 on ESP8266,
  `UdpLink::spare`); the list is at the top of `ota_esphome.cpp`.
- ESP8266 native `arduino` toolchain (default since 2026.10) rejects the registry
  Nanopb manifest (`srcDir: ""`); `components/meshmesh/__init__.py` lib_ignores it
  and uses `libraries/nanopb-runtime` on that toolchain only.
- `poll_connect()` is not implemented for MeshMesh sockets, so components that
  need `socket.require_tcp_client_link()` (tcp_uart, uart_tcp, vnc) will not link.
