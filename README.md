# Bluetooth Auto Toggle (Windhawk Mod)

[![Windhawk Mod](https://img.shields.io/badge/Windhawk-Mod-0078D6.svg)](https://windhawk.net/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue.svg)](https://microsoft.com/windows)
[![Version](https://img.shields.io/badge/Version-1.5.0-green.svg)](#specifications)
[![Architecture](https://img.shields.io/badge/Architecture-x64-success.svg)](#specifications)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A [Windhawk](https://windhawk.net/) tool mod for Windows 10 and 11 that automatically cycles Bluetooth adapter power off and back on in milliseconds when Windhawk boots and a connected Bluetooth peripheral is detected.

---

## Overview and Problem Statement

On Windows 10 and 11 systems especially those utilizing Fast Startup Bluetooth adapters and paired wireless peripherals can encounter driver initialization and power-state synchronization issues following a system boot:

* **Peripheral Wakeup and Audio Pipeline Failures:** Wireless audio endpoints (such as headphones and earbuds) and HID peripherals (mice and keyboards) often display a "Connected" status in Windows while remaining completely unresponsive, failing to route audio, no absolute volume or suffering severe input latency until the Bluetooth radio is power-cycled.
* **Driver Stack Unresponsiveness:** Certain Bluetooth controller drivers fail to reinitialize audio sinks or profile channels cleanly upon cold boots without a manual radio restart via the Windows Action Center or Settings.
* **Redundant Cycling on Idle Systems:** Blindly power-cycling Bluetooth on every startup when no device is paired or actively connected introduces unnecessary radio transitions.

**Bluetooth Auto Toggle** addresses these issues systematically: when Windhawk launches at user logon, the mod observes connected Bluetooth devices through Advanced Query Syntax (AQS) queries. Once a connected device is detected, the mod allows a configurable settle interval for hardware drivers, cycles active Bluetooth radios off and back on within configurable milliseconds, and ensures uninterrupted device reconnection.

---

## Key Features

* **Startup & Manual Turn-On Cycle:** Automatically cycles Bluetooth off and back on at startup if active. If Bluetooth was OFF during boot, the mod listens for when you manually turn it ON later and automatically triggers the fast toggle cycle.
* **Device-Aware Activation:** Evaluates device connectivity before initiating cycling, ensuring that idle systems without connected peripherals are not cycled unnecessarily.
* **Continuous Device Monitoring:** Optionally monitors for connected devices and cycles Bluetooth whenever any eligible Bluetooth device connects throughout the day.
* **Per-Device Target Filtering:** Supports allowing all connected Bluetooth devices by default or restricting auto-toggle initiation to selected devices using flexible keyword and token matching (explicit allowlist or blocklist rules).
* **Configurable Post-Connection Settle Delay:** Introduces a configurable delay (default: 2,000 ms) after device detection to ensure the driver stack and profile layers have settled before executing the toggle.
* **Millisecond Precision Control:** Provides granular configuration over startup settle timing, discovery retry intervals, and radio off-to-on duration in milliseconds.
* **Isolated Tool Mod Architecture:** Executes inside an isolated, dedicated `windhawk.exe` background process using official Windhawk tool mod conventions, preventing any injection into `explorer.exe` or the Windows desktop shell.
* **Hardware Stack Cold-Boot Discovery:** Implements exponential-like discovery retry polling to handle scenarios where the Windows Bluetooth service (`bthserv`) or physical adapter initialization is delayed during startup.
* **State-Safe Radio Operation:** Inspects the active power state of each radio (`RadioState::On`) prior to cycling, ensuring that radios in Airplane mode or administratively disabled states remain untouched.
* **Persistent Session Deduplication:** Employs Windows Terminal Services (WTS) logon timestamps coupled with persistent Windhawk binary storage (`Wh_GetBinaryValue` / `Wh_SetBinaryValue`) to ensure the mod executes only once per logon session, surviving tool process restarts.
* **Safe Power Restoration & Crash Recovery:** Ensures radios are commanded back on with retries even if the mod is unloaded mid-cycle. Additionally tracks cycles persistently (`cycleInProgress`) so that if a cycle is ever interrupted by an unexpected process kill or system crash while the radio is off, Bluetooth is automatically restored back to ON upon the next launch (an interrupted cycle can leave Bluetooth off until the mod runs again, and `startupBluetoothState` changes persist globally in Windows even after the mod is disabled).
* **Live Configuration Testing:** Supports on-demand verification through the `forceToggleOnSettingsChange` setting, allowing immediate testing from the Windhawk configuration interface without requiring a system reboot.

---

## Installation and Configuration

### Prerequisites
1. Windows 10 (version 1809 or later) or Windows 11.
2. [Windhawk](https://windhawk.net/) (v1.4 or later recommended).

### Adding the Mod to Windhawk
1. Open the **Windhawk** application.
2. Navigate to **Settings** (gear icon) and verify **Developer mode** is enabled under the Developer tab.
3. In the **Developer** tab, select **New Mod**.
4. Replace the default template with the complete contents of [`bluetooth-auto-toggle.wh.cpp`](./bluetooth-auto-toggle.wh.cpp).
5. Click **Compile and inject** (or **Compile and test**) in the top-right toolbar. Windhawk will compile the source code via Clang and launch the tool process.

### Configuration Settings Reference

Settings can be customized directly within the mod details view in Windhawk:

| Setting | Default | Description |
| :--- | :---: | :--- |
| **Startup Bluetooth State** | `unchanged` | Initial power state enforcement at startup: force Bluetooth ON (`on`, ensures Bluetooth is active at startup even if turned off before shutdown), force Bluetooth OFF (`off`, stays OFF and automatically executes the fast toggle when you manually turn it back on later), or leave unchanged (`unchanged`, retains Windows state). Note: Windows persists radio states globally across reboots, so any state enforced by this setting remains in effect even if the mod is later disabled. |
| **Activation Mode** | `deviceConnected` | Mode selection: on startup (`startup`, cycles if ON, or triggers on manual turn-on if OFF at boot), or only after a connected Bluetooth device is detected (`deviceConnected`). |
| **Toggle on Every Device Connection** | `false` | Continuously monitors and cycles Bluetooth whenever any eligible Bluetooth device connects throughout the session (with a 60-second post-cycle cooldown per dropped device to prevent reconnection loops; briefly disconnects active devices). Overrides single-cycle limit for new device connections. |
| **Apply to all devices by default** | `true` | If enabled, any connected Bluetooth device without a matching rule can initiate the auto-toggle in `deviceConnected` mode or continuous monitoring. Disable this to only trigger for enabled devices in Target Devices List. |
| **Target Devices List** | `[]` | Filter specific Bluetooth devices by name or keyword (e.g., `Sony`, `AirPods`, `WH-1000XM4`) with an individual `Enable Auto-Toggle` switch per rule. Applies to `deviceConnected` mode and continuous monitoring. Rules are evaluated top-to-bottom and the first matching rule wins. |
| **Delay After Device Found (ms)** | `2000` | Settle time in milliseconds to wait after device detection before initiating the power cycle (applied in device-connected mode and to connection-triggered runs). |
| **Device Connection Wait Timeout (seconds)** | `60` | Maximum time window to wait for a device to connect after boot (`0` waits indefinitely until a device is detected). |
| **Startup Settle Delay (ms)** | `2000` | Initial hold time after tool launch before polling hardware, ensuring kernel driver stabilization. |
| **Toggle Off-to-On Duration (ms)** | `500` | Duration in milliseconds the radio remains powered off before issuing the power-on command. |
| **Radio Detection Retries** | `10` | Maximum retry count for radio discovery if the Bluetooth adapter is not immediately reported by the system. |
| **Radio Retry Interval (ms)** | `500` | Interval in milliseconds between discovery attempts. |
| **Toggle Only Once Per Logon Session** | `true` | Prevents redundant execution on startup if Windhawk is restarted or settings are reloaded within the same Windows session. |
| **Re-toggle on Settings Save** | `false` | Bypasses session markers, startup delays, and device checks to perform an immediate diagnostic cycle when settings are saved. |

---

## Technical Architecture and Implementation

The mod is engineered to meet strict system-stability and driver-safety requirements:

1. **Process Isolation**
   - Configured via `@include windhawk.exe` to run exclusively as a companion tool process.
   - Decoupled from Windows Explorer and core OS UI components to eliminate shell instability risks.

2. **Asynchronous Non-Blocking Execution**
   - Mod initialization (`Wh_ModInit` / `WhTool_ModInit`) completes immediately, avoiding OS watchdog timeouts.
   - All polling, WinRT async invocations, and wait states execute on a dedicated background worker thread (`BluetoothWorkerThread`) initialized within a Multi-Threaded Apartment (MTA).

3. **Hardware State Transition Safety**
   - Instantaneous 0 ms radio toggling can cause Bluetooth firmware or hardware controllers to reject commands (`RadioAccessStatus::Denied`).
   - The configurable `toggleDelayMs` ensures physical radios enter full low-power state before receiving the power-on instruction.

4. **Exception Handling and Resiliency**
   - Direct WinRT API access (`Windows.Devices.Radios.Radio`, `Windows.Devices.Bluetooth.BluetoothDevice`, `Windows.Devices.Enumeration.DeviceInformation`) is wrapped in structured `try...catch` handlers.
   - Radio names and references are cached to avoid unhandled `winrt::hresult_error` exceptions during power-down transitions.

---

## Specifications

* **Target Process:** `windhawk.exe` (dedicated tool mod process)
* **Toolchain:** Clang / LLVM (MinGW-w64 target) via the Windhawk Compiler suite
* **Compiler Flags / Dependencies:** `-lole32 -loleaut32 -lruntimeobject -lshell32 -lwtsapi32`
* **Windows Runtime APIs:** `Windows.Devices.Radios`, `Windows.Devices.Bluetooth`, `Windows.Devices.Enumeration`
* **Resource Profile:** Zero idle CPU consumption; sleeps on OS event handles (`g_hStopEvent`, `g_hTriggerEvent`, `g_hWakeEvent`) and event-driven Windows Runtime device watcher callbacks.

---

## Changelog

### v1.5.0
* **Reconnection Loop Fix:** Fixed repeated Bluetooth off-on cycles in continuous monitoring (`toggleOnEveryDeviceConnection`) when a device briefly disconnects and reconnects shortly after a cycle, using a chronological event queue and a full 60-second post-cycle cooldown per dropped device ID and name.
* **Persistence & Recovery Documentation:** Added documentation noting that `startupBluetoothState` changes persist globally in Windows even after the mod is disabled, and that an interrupted cycle can leave Bluetooth off until the mod runs again.

### v1.4.0
* **Per-Device Target Filtering:** Added `applyToAllDevices` (enabled by default) and `targetDevices` list settings so users can selectively allow or exclude specific Bluetooth devices from initiating an auto-toggle.
* **Smart Device Matching:** Implemented case-insensitive substring and token matching with stop-word filtering, evaluated top-to-bottom where the first matching rule wins.
* **Filter-Aware Startup & Event Watcher:** Updated both startup `deviceConnected` detection and runtime `DeviceWatcher` monitoring to evaluate per-device rules, ignore excluded peripherals, and avoid redundant settle delays on connection-triggered runs.

### v1.3.0
* **Continuous Device Monitoring:** Added `toggleOnEveryDeviceConnection` setting to continuously monitor and power-cycle Bluetooth on every newly connected Bluetooth device throughout the session.
* **Event-Driven Device Watcher:** Replaced polling with Windows Runtime `DeviceWatcher` (`System.Devices.Aep.IsConnected`) for zero idle CPU overhead.
* **Reconnection Loop Prevention:** Tracks devices dropped during radio cycling (`g_droppedByCycle`) so subsequent reconnection of active devices does not trigger redundant cycles.

### v1.2.0
* **Activation Modes:** Replaced `onlyWhenDeviceConnected` with `activationMode` option allowing users to toggle immediately at startup or only when a connected device is detected.
* **Startup Power State Enforcement:** Added `startupBluetoothState` setting to ensure Bluetooth is powered ON or OFF at Windows boot, or leave Windows state unchanged.
* **Manual Turn-On Listener:** When Bluetooth starts in an OFF state, the mod automatically listens for manual activation to trigger the fast cycle.
* **Sequence Optimization:** Radio discovery and power state enforcement now run before device connection checks.

### v1.1.0
* **Device-Aware Activation:** Added `onlyWhenDeviceConnected` setting allowing users to only cycle after a connected Bluetooth device is detected.
* **Session Persistence:** Added Windows Terminal Services (WTS) logon session tracking via binary values to persist execution state across process restarts.

### v1.0.0
* Initial release with device-aware Bluetooth off-on cycling, millisecond timing configuration, and cold-boot hardware retry handling.

---

## License

This project is licensed under the [MIT License](LICENSE).
