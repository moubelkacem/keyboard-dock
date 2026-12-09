# Keyboard Dock

A small Windows utility for programmers on unfamiliar keyboards. Press a shortcut anywhere, type what you need (`backslash`, `pipe`, `at`, `arrow`…) and Keyboard Dock shows the exact keys that type it on **this** computer's keyboard layout (for example `AltGr + 8` on French AZERTY), highlights them on an on-screen keyboard, and can type the symbol into your app with Enter. Offline, no account, no keystroke logging. Free for the community.

## Requirements

- Windows 10 or 11, 64-bit (x64 or ARM64) to run
- .NET 10 SDK to build (<https://dotnet.microsoft.com/download>)
- Internet on the first build (NuGet packages)
- Python 3, only to regenerate the symbol catalog

## Build

```powershell
.\scripts\build.ps1                                   # restore + build (Release)
.\scripts\test.ps1                                    # unit, integration and UI tests
dotnet run --project src\KeyboardDock.App -c Release  # run
.\scripts\publish.ps1                                 # release folder + zip in artifacts\
```

Owner documentation (docs, packaging, release steps) is in [docs/README.md](docs/README.md).
