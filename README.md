# Self-contained WinUI AnyCPU build fails without a RID

On x64 Windows, with .NET SDK 10.0.404 and the Windows SDK installed:

```powershell
dotnet build
```

The build fails with Windows App SDK 2.7.0:

```text
WindowsAppSDKSelfContained requires a supported Windows architecture.
```

The .NET SDK selects `DefaultAppHostRuntimeIdentifier=win-x64`, but
`GetWindowsAppSDKNativePlatform` only checks `Platform` and
`RuntimeIdentifier`. With the default `Platform=AnyCPU` and an empty RID,
it rejects the build.

An explicit RID succeeds:

```powershell
dotnet build -r win-x64
```

Expected: when building a self-contained app with AnyCPU and no explicit RID,
use the architecture of the apphost chosen by the .NET SDK. An explicit RID
or platform must take precedence, and unresolvable architectures must still
produce an error. This example does not reference MAUI.
