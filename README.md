<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="DiskHips — Intercept and guard critical disk sectors in Ring 0" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

[![Release](https://img.shields.io/github/v/release/MMitsuha/DiskHips?style=flat-square&color=10b981)](https://github.com/MMitsuha/DiskHips/releases)
[![Demo Video](https://img.shields.io/badge/demo-Bilibili-FB7299?style=flat-square)](https://www.bilibili.com/video/BV1HZ4y1M79J)
![Language](https://img.shields.io/badge/C%2B%2B-KMDF%20%2F%20Win32-00599C?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-x86%20%2F%20x64-0078D6?style=flat-square)

<p>
  <strong>Protect critical sectors of the hard disk via a Windows kernel-mode HIPS driver</strong><br>
  Hooks <code>\Driver\Disk</code> <code>IRP_MJ_WRITE</code> requests, suspends writes targeting protected MBR &amp; partition sectors, and prompts the user in real time to allow or deny each operation.
</p>

<p>
  <a href="#demo--releases">Demo &amp; Releases</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#ioctl-protocol">IOCTL Protocol</a> ·
  <a href="#build--usage">Build &amp; Usage</a> ·
  <a href="#project-structure">Project Structure</a>
</p>

</div>

> [!WARNING]
> **Kernel Driver Notice**: `DiskHips` installs a kernel-mode hook on `\Driver\Disk` (`IRP_MJ_WRITE`) using `InterlockedExchange64`. Test only in an isolated virtual machine with Windows test-signing enabled (and PatchGuard considerations accounted for on 64-bit systems).

---

## Demo & Releases

- **Video Demo (Bilibili)**: [Watch DiskHips in action (BV1HZ4y1M79J)](https://www.bilibili.com/video/BV1HZ4y1M79J)
- **Prebuilt Binaries**: Download from [GitHub Releases](https://github.com/MMitsuha/DiskHips/releases) (latest: [`V1.0.0.4`](https://github.com/MMitsuha/DiskHips/releases/tag/V1.0.0.4))

---

## Features

- **Automatic Critical Sector Discovery**: `UserInput` queries `HKLM\SYSTEM\CurrentControlSet\Services\disk\Enum\Count`, opens each `\\.\PhysicalDriveN`, parses the MBR and extended partition chain (`ParseSectorOfMBR`), and registers every partition-table and partition-start sector with the driver.
- **Expert Mode & Custom Sectors**: Optionally enter additional space-separated 512-byte sector indices to guard, and choose whether to hide the console window while monitoring in the background.
- **Ring-0 `IRP_MJ_WRITE` Interception**: `FSDHook` atomically swaps `\Driver\Disk`'s `IRP_MJ_WRITE` dispatch entry to `FilterFunction`. Writes targeting a guarded sector are marked `STATUS_PENDING` (`IoMarkIrpPending`) with a cancel routine (`CancelRoutine`) until user decision.
- **Multithreaded Interactive Alerts & Audit Log**: When a protected sector write occurs, `UserInput` spawns a dedicated `WarningThread` that converts the NT image path to a DOS path (`NtPathToDosPathW`), logs event details (process name, PID, DOS path, sector number, offset, length, IRP address) to `Warns.log`, and displays a system-modal `MessageBoxW` (`Yes` = Deny / `No` = Allow).
- **Kernel-Mode C++ Support**: Includes a lightweight Ring-0 C++ runtime (`UsingCPP.hpp` / `UsingCPP.cpp`, pool tag `'WKDV'`) backing `std::vector` and RAII wrappers (`DeviceHandler`, `MessengerDevice<T>`, `DiskHandler`, `FSDHook`).

---

## Architecture

```mermaid
flowchart LR
    subgraph UserMode["User Mode (UserInput.exe)"]
        U1["RecordAllSectors() — Parse MBR & EBR"]
        U2["LoadNTDriver('MH', DiskHips_*.sys)"]
        U3["Wait Global/DHEvent + READ_DISKHIPS_DATA"]
        U4["WarningThread — Log Warns.log & MessageBoxW"]
    end

    subgraph KernelMode["Kernel Mode (DiskHips.sys)"]
        K1["Driver/Disk IRP_MJ_WRITE Hook (FSDHook)"]
        K2["FilterFunction() — Check WarningSectors"]
        K3["Pending IRP Queue (g_PendingIrp + CancelRoutine)"]
        K4["MessengerDevice (USER_BUFFER, DHDevice)"]
    end

    U2 --> K4
    U1 -->|"IOCTL ADD_DENY_SECTOR / ENABLE_MONITOR"| K4
    K1 --> K2
    K2 -->|"Non-protected sector"| K1
    K2 -->|"Protected sector (STATUS_PENDING)"| K3
    K2 -->|"WriteData + Signal Event"| K4
    K4 --> U3
    U3 --> U4
    U4 -->|"IOCTL WRITE_DISKHIPS_DATA (Allow / Deny)"| K3
```

---

## IOCTL Protocol

Defined in [`Public.hpp`](Public.hpp) (device `\Device\DHDevice`, symbolic link `\\.\DHLink`, synchronization event `Global\DHEvent` / `\BaseNamedObjects\DHEvent`):

| IOCTL Macro | Function Code | Access | Payload | Description |
| :--- | :--- | :--- | :--- | :--- |
| `READ_DISKHIPS_DATA` | `0x1C00` | `FILE_READ_ACCESS` | Output `USER_BUFFER` | Reads the latest intercepted disk-write event and releases the kernel producer lock |
| `WRITE_DISKHIPS_DATA` | `0x1C01` | `FILE_WRITE_ACCESS` | Input `USER_CHOOSE` | Completes a pending IRP as `STATUS_ACCESS_DENIED` or forwards it to the original `\Driver\Disk` handler |
| `ENABLE_DISKHIPS_MONITOR` | `0x1C02` | `FILE_ANY_ACCESS` | — | Installs the `IRP_MJ_WRITE` hook on `\Driver\Disk` |
| `DISABLE_DISKHIPS_MONITOR` | `0x1C03` | `FILE_ANY_ACCESS` | — | Restores the original `\Driver\Disk` handler and cancels pending IRPs |
| `ADD_DENY_SECTOR` | `0x1C04` | `FILE_WRITE_ACCESS` | Input `UINT64` | Appends a 512-byte sector index to `WarningSectors` |
| `DEL_DENY_SECTOR` | `0x1C05` | `FILE_WRITE_ACCESS` | Input `UINT64` | Removes a sector index from `WarningSectors` |

---

## Build & Usage

### Prerequisites

- **Visual Studio 2019** (`v142` toolset)
- **Windows Driver Kit (WDK) 10** (`WindowsKernelModeDriver10.0`, targeting Windows 7 Desktop x86/x64)

### Building from Source

1. Open [`DiskHips.sln`](DiskHips.sln) in Visual Studio.
2. Select `Release | x64` (or `Release | x86`).
3. Note: [`DiskHips/DiskHips.vcxproj`](DiskHips/DiskHips.vcxproj) and [`UserInput/UserInput.vcxproj`](UserInput/UserInput.vcxproj) contain author-local post-build copy commands (`copy F:\CodeSpace\DiskHips\...`). Update or clear those Post-Build Events in project properties if building on another path.
4. Build both `DiskHips` (driver) and `UserInput` (controller).

### Running in a Test VM

1. Place `UserInput.exe` alongside `DiskHips_x64.sys` (for 64-bit builds) or `DiskHips_x86.sys` (for 32-bit builds) in the same directory.
2. Run `UserInput.exe` as **Administrator** (manifest requests `RequireAdministrator`).
3. `UserInput` automatically registers and starts the kernel driver service (`MH`), discovers critical MBR/partition sectors, prompts for Expert Mode and Console Window Hide options, and begins monitoring writes.

---

## Project Structure

```text
DiskHips/
├── DiskHips.sln                     # Visual Studio solution (Driver + UserInput)
├── Public.hpp                       # Shared IOCTL codes, device/event names, USER_BUFFER & USER_CHOOSE
├── DiskHips/                        # Kernel-mode KMDF driver (C++)
│   ├── Main.cpp                     # DriverEntry, FilterFunction, IoControlDispatch, CancelRoutine
│   ├── FSDHook.hpp / .cpp           # InterlockedExchange64 MajorFunction hook manager
│   ├── MessengerDevice.hpp          # Kernel-to-user synchronized message device template
│   ├── DeviceHandler.hpp / .cpp     # Device object & symbolic link RAII wrapper
│   ├── DiskHandler.hpp / .cpp       # Kernel ZwReadFile/ZwWriteFile disk helper
│   ├── UsingCPP.hpp / .cpp          # Kernel C++ new/delete, atexit, static constructors runtime
│   ├── ErrorCode.hpp                # Custom bugcheck error codes
│   ├── Includes.hpp / Undisclosed.hpp
│   └── DiskHips.vcxproj
└── UserInput/                       # User-mode controller & alert UI (C++ / Win32)
    ├── Main.cpp / .hpp              # Service loader, IOCTL event loop, WarningThread & Warns.log
    ├── Functions.cpp / .hpp         # MBR/EBR partition parser (ParseSectorOfMBR) & disk enumeration
    ├── DiskHander.cpp / .hpp        # Win32 PhysicalDrive sector reader/writer
    ├── LoadNTDriver.cpp / .hpp      # SCM NT driver load/unload utilities
    ├── OldList.cpp / .hpp           # Doubly-linked list helpers
    ├── Structs.hpp / NTFS.hpp       # Partition entry & NTFS on-disk definitions
    └── UserInput.vcxproj
```
