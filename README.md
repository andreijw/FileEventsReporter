# FileEventsReporter

A Windows file-system minifilter driver I built for fun, to explore the Filter Manager and kernel-mode development outside of work. It comes with a small C++ console that loads and unloads the driver.

## What it does

- **Driver (`FileEventsReporterDriver/`):** a minifilter that registers pre- and post-operation callbacks for `IRP_MJ_CREATE`, `IRP_MJ_READ`, `IRP_MJ_WRITE` and `IRP_MJ_SET_INFORMATION` (which covers renames and deletes), and logs each operation with `DbgPrint`. View the output in WinDbg or Sysinternals DebugView.
- **Console (`src/`):** a C++ CLI that registers and starts the driver as a service through the Service Control Manager, and stops it again. While it runs, it accepts these commands:
  - `start`: load the minifilter and start reporting file events
  - `unload`: unload the minifilter
  - `exit`: unload the minifilter and quit

## Design

- `FltRegisterFilter` and `FltStartFiltering` in `DriverEntry`; `FltUnregisterFilter` on unload
- One shared pre/post callback pair for every registered major function, so adding an operation is a one-line change to the registration table
- The console reads one command per line and maps it through a command table (`include/Constants.h`)
- CodeQL scans the code on every push and pull request

## Ideas for next steps

- Send events to user mode through a filter communication port (`FltCreateCommunicationPort`) instead of `DbgPrint`, and show them in the console
- Filter by process or path, and add a simple allow/block policy
- Unit tests for the console and a driver test on a VM

## Requirements

- Windows 10 or later, on a test VM (a buggy driver can crash the machine)
- Visual Studio 2022 with the Windows Driver Kit (WDK)
- CMake 3.28 or later
- Test signing enabled on the VM: `bcdedit /set testsigning on`, then reboot

Memory profiling of the console was done with Dr. Memory.

## Build the console

```sh
mkdir out
cd out
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --config Release
```

## Build the driver

Open `FileEventsReporterDriver/FileEventsReporterDriver.sln` in Visual Studio and build it. This produces `FileEventsReporterDriver.sys`.

### Sign the driver (test certificate)

From a Developer Command Prompt for Visual Studio, running as administrator:

```sh
makecert -r -pe -ss PrivateCertStore -n "CN=TestCert" TestCert.cer
certmgr.exe -add TestCert.cer -s -r localMachine trustedpublishers
certmgr.exe -add TestCert.cer -s -r localMachine root

signtool sign /v /s PrivateCertStore /n "TestCert" /t http://timestamp.digicert.com /fd SHA256 .\x64\Debug\FileEventsReporterDriver\FileEventsReporterDriver.sys
```

### Generate and sign the catalog file

```sh
Inf2Cat /driver:"<build output folder>\FileEventsReporterDriver" /os:10_X64
signtool sign /v /s PrivateCertStore /n "TestCert" /t http://timestamp.digicert.com /fd SHA256 "<build output folder>\FileEventsReporterDriver\fileeventsreporterdriver.cat"
```

### Install and verify

```sh
pnputil /add-driver path\to\FileEventsReporterDriver.inf /install
signtool verify /kp path\to\FileEventsReporterDriver.sys
```
