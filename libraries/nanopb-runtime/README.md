# nanopb-runtime

Verbatim copy of the Nanopb runtime (`pb.h`, `pb_common.*`, `pb_decode.*`,
`pb_encode.*`) from the PlatformIO package `nanopb/Nanopb` 0.4.93 (zlib license,
see `LICENSE.txt`).

Why: since ESPHome 2026.10 the ESP8266 platform builds with the native `arduino`
toolchain by default. Its library builder rejects the upstream Nanopb manifest
(`"srcDir": ""` -> "Library nanopb__Nanopb declares srcDir '' which does not
exist"). `components/meshmesh/__init__.py` therefore `lib_ignore`s the registry
Nanopb (also pulled in as an ESPMeshMesh dependency) and adds this folder as a
local `file://` library on that toolchain only. ESP32 (ESP-IDF) and the
PlatformIO toolchain keep using the registry package.
