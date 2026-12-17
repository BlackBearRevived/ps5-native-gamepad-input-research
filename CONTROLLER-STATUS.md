# Controller status: battery, cable and device information

What a native application can learn about a connected controller beyond its
input records, and what needs a payload. Everything here was observed on a
PS5 with one DualSense (USB ids 054c:0ce6) connected over Bluetooth and, for
some tests, a USB cable. A wireless keyboard/mouse receiver (046d:c52b) was
also attached.

## Summary

| Information | From an application | From an ELF-loader payload |
| --- | --- | --- |
| HID device id of an open pad | `scePadGetDeviceId` | Scan, see [Device ids](#device-ids) |
| Cable attached | Device record byte +0x8B | Same, or power source |
| Touchpad resolution and density, stick dead zones | `scePadGetControllerInformation` | Device record |
| Controller firmware build date | Device record | Device record |
| **Battery level and charge state** | **Not available** | `/dev/hid` battery request |

The battery level is the one value an application cannot read. Every route
tried from a game or app process failed; a payload started by the ELF loader
reads it directly. [ps5-hid-service](https://github.com/BlackBearRevived/ps5-hid-service)
is a payload that does this and serves the result to applications as JSON
over HTTP on `127.0.0.1:9330`.

## Device ids

`scePadGetDeviceId(handle, &id)` writes the HID device id of the controller
behind an open pad handle. The device-information and battery requests below
take this id, not the pad handle: given the handle, they fail with
`0x803B0003`.

- **Ids are not stable.** The same DualSense was `0x00090300`, `0x00150300`
  and `0x001b0300` in different sessions. Read the id again after a
  reconnection (when `connection_generation` changes) instead of storing it.
- **A DualSense is two devices.** The pad has an id ending in `0300` and has
  a battery. A second node, ending in `0500`, has the same USB ids and no
  battery.
- The receiver appeared as `0x00070100` and `0x00080000`.

Every id seen so far has a zero low byte. A payload without a pad handle can
find devices by trying each id `n << 8` for `n` below `0x10000`; the 65,536
requests take about 80 ms.

## Device record

`scePadGetDeviceInfo(id, out)` fills a 168-byte record for a device id. It
works inside an application. The record is the reply to `/dev/hid` ioctl
`0xC0184852`, command 0, which a payload can send directly
([request block](#dev-hid-requests)).

| Offset | Size | Observed content |
| ---: | ---: | --- |
| `0x04` | 4 | The device id |
| `0x08` | 6 | Six bytes that look like the controller's Bluetooth address |
| `0x10` | 2 | USB vendor id (`0x054C`) |
| `0x12` | 2 | USB product id (`0x0CE6`) |
| `0x24` | 16 | Controller firmware build date, text (`Dec 16 2021`) |
| `0x34` | 16 | Controller firmware build time, text (`05:15:19`) |
| `0x84` | 4 | Equals the value `scePadGetCapability` returns (`0x80017FB7`) |
| `0x8B` | 1 | **1 while a USB cable is attached, 0 without** |
| `0x9C` | 4 | Touchpad density in pixels per millimetre × 100 (4486) |
| `0xA0` | 2 | Touchpad width (1920) |
| `0xA2` | 2 | Touchpad height (1080) |
| `0xA4` | 1 | Left stick dead zone (13) |
| `0xA5` | 1 | Right stick dead zone (13) |

Over about 390 samples in 13 minutes, while the battery went from 25% to 75%
and the cable was plugged in and out, **only byte `0x8B` changed**. The
record carries the cable state but no battery level.

`scePadGetVersionInfo(id, out)` returns 96 bytes that equal record bytes
`0x24` to `0x83`.

## Controller information

`scePadGetControllerInformation` reports the touchpad and stick values above:
a 1920×1080 touchpad at 44.86 pixels per millimetre and dead zones of 13 for
both sticks. It has no battery or charging field; its output did not change
over a plug and unplug cycle.

## Battery

### From an application: not available

Each of these was tried inside a game/app process, with plug and unplug
cycles where a value could change:

| Route | Result |
| --- | --- |
| `/dev/hid` battery request (any descriptor, libScePad's own included) | `EPERM` |
| `sceHidControlGetBatteryState` after a successful `sceHidControlInit` | -1 (`EPERM`) |
| `/dev/hid` power-source request (command 5) | `EPERM` |
| `scePadReadState` record and its trailing bytes | No battery field; unchanged by the cable |
| `scePadGetControllerInformation`, `scePadGetVersionInfo`, `scePadDeviceClassGetExtendedInformation`, `scePadGetInfo` | No battery field |
| `scePadReadStateExt`, `scePadGetExtControllerInformation`, `scePadGetExtensionUnitInfo`, `scePadGetFeatureReport` | `0x80920101` |
| `scePadGetFeatureReport2`, `scePadGetBluetoothAddress` | `0x80920007` |
| `scePadReadHistory`, `scePadGetLicenseControllerInformation` | -1 |

An application can still show whether a cable is attached, from record byte
`0x8B`.

### From a payload

A payload started by the ELF loader can open `/dev/hid` and send the battery
request, ioctl `0xC0184853` with command 0. The driver writes 8 bytes:

| Offset | Size | Content |
| ---: | ---: | --- |
| 0 | 4 | Charge state |
| 4 | 1 | Level, percent |
| 5 | 3 | Zero |

| State | Observed when |
| ---: | --- |
| 0 | On battery |
| 1 | Charging over a USB cable |

No other state has been seen; a full battery has not been observed yet. The
level rose while charging and fell on battery. Every level seen ended in 5
(25, 45, 55, 65, 75), which suggests 10-point steps. Right after a cable was
removed the level read 10 points high for about 12 seconds before settling.

Command 5 on the same ioctl returns a 32-bit value: 3 while a cable is
attached, 0 without.

Devices without a battery (the second DualSense node, the receiver) answer
the battery request with "no such device".

### `/dev/hid` requests

Both ioctls take the same 24-byte block:

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 1 | Command |
| 1 | 3 | Zero |
| 4 | 4 | Device id |
| 8 | 8 | Zero |
| 16 | 8 | Pointer to the reply buffer |

A 256-byte reply buffer is enough for every command used here.

| Ioctl | Command | Reply |
| --- | ---: | --- |
| `0xC0184852` | 0 | 168-byte device record |
| `0xC0184853` | 0 | 8-byte battery reading |
| `0xC0184853` | 5 | 32-bit power source |

**Failures are not -1.** The driver returns a status code from `ioctl`:
`0x803B0003` for an unknown id (record request) and `0x803B0004` for an
unknown id or a device without a battery (battery request). `errno` is set
to `ESRCH` only on the process's main thread. On any other thread it stays
0, so code that checks `errno` there mistakes every failure for success and
reads an empty reply. Check the return value itself.

## Open questions

- The charge state of a full battery.
- Whether the level really moves in 10-point steps.
- The same requests with a DualSense Edge, and with a controller connected
  only over USB.
