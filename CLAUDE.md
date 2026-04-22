# CLAUDE.md

Quick-reference for Claude/agents working in this repository. Keep terse.

## What this is

ClickPaste — Windows tray app (.NET Framework 4.8, WinForms, C#) that pastes clipboard text as simulated keystrokes into a target window. Used for VM consoles / RDP / browser VM consoles (VMware, vSphere, Azure, Citrix) and other targets where Ctrl+V doesn't work.

## Key files

- [Program.cs](Program.cs) — entry point, tray icon, hotkey dispatch, `StartTyping()` loop, `TypeMethod` enum
- [Native.cs](Native.cs) — Win32 P/Invokes. **The core typing logic lives in `SendCharViaScanCode`** (line ~195). Read this before changing anything keyboard-related.
- [HotKeyManager.cs](HotKeyManager.cs) — global hotkey registration
- [SettingsForm.cs](SettingsForm.cs) + `.Designer.cs` — settings dialog
- [Properties/Settings.settings](Properties/Settings.settings) — user settings schema (also has auto-generated `Settings.Designer.cs`)
- [Properties/AssemblyInfo.cs](Properties/AssemblyInfo.cs) — version info (bump on release)

## Build

Target framework: **.NET Framework 4.8**. Not .NET 5/6/7/8 — this is the old full Framework.

### Tooling required (Windows)

- **Visual Studio Build Tools 2022** (or VS Community 2022) with:
  - Workload `ManagedDesktopBuildTools` (or `ManagedDesktop` for Community)
  - Component `Microsoft.Net.Component.4.8.SDK`
  - Component `Microsoft.Net.Component.4.8.TargetingPack`
- `dotnet` CLI alone is **not enough** — project uses old-style csproj + MSBuild, not SDK-style.

Install command (winget):
```bat
winget install --id Microsoft.VisualStudio.2022.BuildTools ^
  --override "--add Microsoft.VisualStudio.Workload.ManagedDesktopBuildTools --add Microsoft.Net.Component.4.8.SDK --add Microsoft.Net.Component.4.8.TargetingPack --add Microsoft.Component.MSBuild --passive --norestart" ^
  --accept-source-agreements --accept-package-agreements
```

### Build commands

```bash
MSBUILD='/c/Program Files (x86)/Microsoft Visual Studio/2022/BuildTools/MSBuild/Current/Bin/MSBuild.exe'
"$MSBUILD" ClickPaste.sln -t:Restore -v:minimal
"$MSBUILD" ClickPaste.sln -p:Configuration=Debug '-p:Platform=Any CPU' -v:minimal
# Release build — suppress PostBuildEvent to skip sign.bat (GlobalSign cert not present)
"$MSBUILD" ClickPaste.sln -p:Configuration=Release '-p:Platform=Any CPU' -p:PostBuildEvent= -v:minimal
```

Outputs: `bin\Debug\ClickPaste.exe` / `bin\Release\ClickPaste.exe`.

### Gotchas

- `sign.bat` (PostBuildEvent, Release only) requires the upstream's "Collective Software" GlobalSign cert. Always pass `-p:PostBuildEvent=` in this fork.
- Rebuilds fail with MSB3026 file-lock errors if `ClickPaste.exe` is still running. Exit the tray app first.
- AutoItX3 DLLs are bundled in repo root — no AutoIt installation needed despite the `HintPath` in csproj pointing to `C:\Program Files (x86)\AutoIt3\...`.

## Dependencies

- `MouseKeyHook` 5.6.0 (NuGet) — restore via `msbuild -t:Restore`, creates `packages/` folder
- `AutoItX3.Assembly` — bundled DLL in repo root
- `System.Windows.Forms`, `System.Drawing`, `System.Configuration` — standard .NET Framework

## How the typing works — read before touching `Native.cs`

Three methods, user-selectable via radio buttons. All are called per-character in a loop in `Program.StartTyping()`.

1. **`Forms_SendKeys` (TypeMethod=0)**: .NET `SendKeys.SendWait`. Escapes `{}[]+^%~()` via `PrepareKeystrokes`. ASCII-only reliable; fails on AltGr chars.
2. **`AutoIt_Send` (TypeMethod=1)**: Wraps AutoItX.Send. External dependency behavior.
3. **`SendInput_ScanCode` (TypeMethod=3)** — the good one. Uses Win32 `SendInput` with VK + scancode. `SendCharViaScanCode(c)` flow:
   1. Get foreground window's active keyboard layout (HKL).
   2. `VkKeyScanEx(c, hkl)` → returns VK + shift state (bit 0=Shift, 1=Ctrl, 2=Alt).
   3. If unmappable, iterate all installed layouts. If still unmappable, fall back to `SendUnicodeChar` (`KEYEVENTF_UNICODE`).
   4. **AltGr handling**: when shift state has Ctrl+Alt set, send `RAlt` alone with `KEYEVENTF_EXTENDEDKEY` — NOT `LCtrl+LAlt`. Physical AltGr emits a fake-LCtrl flagged as injected; synthetic LCtrl has no such marker and gets interpreted as Ctrl-shortcut by apps (Chrome, VMware, etc.), swallowing the keystroke. This was the root cause of the v1.4.2 @-bug in VMware Remote Console.
   5. **Dead key handling**: if the *output character* `c` is `^ ~ \` ´ ¨ °`, emit a trailing Space after the keypress to commit the dead accent. Must check the char, not the VK — the ¨-key on Swiss-German is dead-key-capable for `ö ü ä`, but its AltGr variant produces `]` which is not dead.

### Historical bugs (v1.4.2 → v1.4.3)

- Iterating all installed layouts and using the *first* match: on multi-layout systems this picks wrong VKs for the active target. Fix: prefer foreground's active layout, iterate only as fallback.
- AltGr sent as `LCtrl + LMENU` without extended flag: caught as shortcut in most apps. Fix: `RMENU` with `KEYEVENTF_EXTENDEDKEY`, no explicit Ctrl.
- Dead-key detection via `MapVirtualKeyEx(vk, VK_TO_CHAR, hkl)` high-bit: false-positive on keys where only the *unshifted* variant is dead (e.g. ¨-key on de-CH). Fix: check if output char `c` is in the small known-dead set.
- `ö`/`ä` disappearing in VMware Remote Console: foreground thread HKL didn't have them. Fix: fall back to other installed layouts, then to `KEYEVENTF_UNICODE`. Skip the Alt+numpad path for non-mappable chars — it doesn't reach Linux guests.

## Distribution

Release files needed (from `bin/Release/`):
- `ClickPaste.exe`, `ClickPaste.exe.config`
- `Gma.System.MouseKeyHook.dll`
- `AutoItX3.Assembly.dll`, `AutoItX3.Assembly.xml`, `AutoItX3.dll`, `AutoItX3_x64.dll`
- `AutoIt_License.html`

Not needed: `.pdb`.

ZIP lives under `dist/ClickPaste-<version>.zip`.

## Git / repo

- Upstream `origin`: `https://github.com/Collective-Software/ClickPaste`
- Thomas's fork `thomas`: `git@github.com:thomasmebes/ClickPaste.git`
- Commits in this fork: `Thomas Mebes <thomas@mebes.ch>`. Set via `git -c user.name=... -c user.email=...` per commit — do NOT modify global git config.

## Testing keyboard changes

Swiss-German (de-CH) is the primary test layout. Test string:
```
echo "Test ü ö ä @ bla {} [] \\ | # ~ ^ €"
```

Targets to verify:
- Local Notepad — sanity baseline.
- VMware Remote Console (vSphere / Workstation) with Linux guest — main real-world case that historically broke.
- Chrome address bar — catches `LCtrl+LAlt+letter` shortcut bug if it regresses.
- VS Code / PowerShell — scripting-character sanity.

Bump `AssemblyVersion` + `AssemblyFileVersion` in [Properties/AssemblyInfo.cs](Properties/AssemblyInfo.cs) on any release.
