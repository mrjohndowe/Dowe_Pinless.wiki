# Operations

The authoritative operational guide is maintained in [`docs/Operations.md`](https://github.com/mrjohndowe/Dowe_Pinless/blob/main/docs/Operations.md).

## Prerequisites

- Disposable Windows 10/11 x64 virtual machine with a snapshot
- Visual Studio 18, Desktop development with C++, MSVC v145, and a Windows 10/11 SDK
- Separate local administrator account with a tested password
- Verified external BitLocker recovery key when BitLocker is enabled

## Build and install

Build `DowePinless.sln` as `Release|x64`, then run from an elevated PowerShell session:

```powershell
.\installer\Install-DowePinless.ps1 -BuildDirectory .\x64\Release
& "$env:ProgramFiles\Dowe Pinless\DowePinlessEnroll.exe"
```

The installer registers the provider and validation service. It does not disable or hide Windows password, PIN, Hello, or recovery providers.

## Recovery and removal

Use a normal Windows sign-in provider if Dowe Pinless validation is unavailable. From an elevated session, run `Uninstall-DowePinless.ps1`. Enrollment data is retained unless `-RemoveEnrollmentData` is explicitly supplied.

