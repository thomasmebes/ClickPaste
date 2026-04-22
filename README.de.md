# ClickPaste

Windows 10/11 Tray-App in C#, die den Inhalt der Zwischenablage als **simulierte Tastatureingaben** in das Fenster tippt, auf das du klickst — statt per Ctrl+V zu pasten.

Nützlich für VM-Konsolen, RDP-Sessions, Remote-Desktop-Tools, Browser-VM-Consoles (VMware, vSphere, Azure, Citrix) und andere Fenster, die normales Paste **nicht** unterstützen oder ignorieren.

## Features

- Text aus der Zwischenablage zeichenweise ins aktive Ziel-Fenster tippen
- Hotkey-Unterstützung (Default: Ctrl+Alt+V)
- Zwei Modi:
  - **Target-Modus**: Hotkey → Fenster anklicken → dort wird getippt
  - **Direkt-Modus**: Hotkey → sofort ins aktuelle Fenster tippen
- Konfigurierbare Delays (vor Start und zwischen Tastenanschlägen)
- Bestätigungsdialog ab N Zeichen (optional)
- Dark-Mode-Support (folgt dem Windows-Theme)
- Vier Typing-Methoden:
  - `Forms.SendKeys` — .NET-Standard, limitiert bei Sonderzeichen
  - `AutoIt Send` — via AutoItX-Bibliothek
  - `SendInput` — direkte Win32 API, korrektes AltGr- und Dead-Key-Handling, funktioniert in VM-Konsolen. **Empfohlen.**

## Version 1.4.3 — Was ist neu

Diese Version fixt drei Bugs in der `SendInput`-Methode, die bei **Swiss-German / deutschen** Tastaturlayouts Sonderzeichen abschneiden:

- **Keyboard-Layout**: verwendet jetzt das aktive Host-Layout mit Fallback auf andere installierte Layouts und Unicode, wenn das Zeichen nicht mappbar ist.
- **AltGr-Simulation**: Zeichen wie `@`, `{`, `}`, `[`, `]`, `\`, `|`, `#`, `€` werden jetzt als `RAlt+Extended` gesendet (statt als `Ctrl+LeftAlt`, was Apps oft als Shortcut abgefangen haben).
- **Dead Keys**: Der Dead-Key-Space-Commit triggert nur noch für tatsächliche Akzentzeichen (`^ ~ ` `` ` `` ´ ¨ °`), nicht mehr fälschlich für AltGr-Belegungen von Dead-Key-Tasten.

## Start

- `ClickPaste.exe` starten — oder in den Autostart-Ordner legen.
- Um in UAC-elevated Fenster zu pasten, muss ClickPaste selbst als Administrator laufen. Dazu ein Shortcut erstellen und in dessen Eigenschaften "Als Administrator ausführen" aktivieren.

## Benutzung

1. Text in die Zwischenablage kopieren.
2. Auf das Tray-Icon klicken (oder Hotkey drücken, Default Ctrl+Alt+V).
3. Auf das Zielfenster klicken — der Zwischenablagen-Text wird dort getippt.

Alternativ: Im Hotkey-Modus "Just start typing" wird direkt ins aktuell fokussierte Fenster getippt, ohne vorher klicken zu müssen.

Mit `Esc` während des Tippens kannst du jederzeit abbrechen.

## Settings

Rechtsklick auf das Tray-Icon → Settings.

- **Typing Method**: Empfohlen ist `SendInput`. Die anderen bleiben für Kompatibilität.
- **Delays**: `milliseconds before start` = Pause bevor das Tippen beginnt; `milliseconds between keys` = Pause zwischen einzelnen Tastenanschlägen (erhöhen falls Zeichen verschluckt werden).
- **Hot Key**: Tastenkombi zum Starten. Leeres Textfeld = kein Hotkey.
- **Confirm if pasting more than N keystrokes**: Warnt vor versehentlichem Paste grosser Texte.

## Beenden

Rechtsklick Tray-Icon → Exit.

---

# Build-Anleitung (Windows 11)

## Voraussetzungen

Um ClickPaste aus dem Quellcode zu kompilieren, brauchst du:

### 1. Visual Studio Build Tools 2022

Entweder **VS Community 2022** (mit Forms-Designer) oder die schlanke **Build Tools 2022** (Command-Line only, ~2-3 GB):

```bat
winget install --id Microsoft.VisualStudio.2022.BuildTools ^
  --override "--add Microsoft.VisualStudio.Workload.ManagedDesktopBuildTools --add Microsoft.Net.Component.4.8.SDK --add Microsoft.Net.Component.4.8.TargetingPack --add Microsoft.Component.MSBuild --add Microsoft.Net.ComponentGroup.TargetingPacks.Common --passive --norestart" ^
  --accept-source-agreements --accept-package-agreements
```

Installiert:
- MSBuild + C#-Compiler (`csc`)
- **.NET Framework 4.8 SDK + Targeting Pack** (zwingend — das Projekt zielt auf `v4.8`)
- Windows Forms Build-Komponenten (Resgen für `.resx`-Dateien)

### 2. .NET Framework 4.8 Runtime (auf Ziel-PCs)

Auf Windows 10 20H1+ und Windows 11 bereits vorinstalliert. Für ältere Systeme: [dotnet.microsoft.com/download/dotnet-framework/net48](https://dotnet.microsoft.com/download/dotnet-framework/net48).

### 3. Keine AutoIt-Installation nötig

Die AutoItX-DLLs sind direkt im Repo-Root (`AutoItX3.Assembly.dll`, `AutoItX3.dll`, `AutoItX3_x64.dll`) — MSBuild findet sie dort.

## Build

MSBuild liegt nach der Installation unter:
```
C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe
```

Developer Command Prompt öffnen (setzt PATH-Variablen):
```bat
"C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\VsDevCmd.bat"
```

Dann im Repo-Verzeichnis:
```bat
rem NuGet-Pakete wiederherstellen (MouseKeyHook)
msbuild ClickPaste.sln -t:Restore

rem Debug-Build (kein Signing, kein Zertifikat nötig)
msbuild ClickPaste.sln -p:Configuration=Debug -p:Platform="Any CPU"

rem Release-Build (ohne Post-Build-Signing)
msbuild ClickPaste.sln -p:Configuration=Release -p:PostBuildEvent=
```

Output: `bin\Debug\ClickPaste.exe` bzw. `bin\Release\ClickPaste.exe`.

**Hinweis**: Der Original-Build hat einen `sign.bat`-PostBuildEvent, der in Release mit einem GlobalSign-Zertifikat von "Collective Software" signiert. Ohne dieses Zertifikat schlägt das fehl — deshalb `-p:PostBuildEvent=` zum Deaktivieren.

## Dependencies

- **.NET Framework 4.8** (target framework)
- **MouseKeyHook** 5.6.0 (NuGet — Hotkey-Capture)
- **AutoItX3.Assembly** (bundled — optionale AutoIt Send-Methode)
- **System.Windows.Forms** (Standard .NET Framework)

## Distribution

Für den Versand an andere: Inhalt von `bin\Release\` zippen (ohne `.pdb`). Empfänger brauchen nur die ZIP entpacken und `ClickPaste.exe` starten.

Windows SmartScreen zeigt beim ersten Start die Warnung "unbekannter Herausgeber" — das ist normal für unsigned Builds. Klick auf "Weitere Informationen" → "Trotzdem ausführen". Für signierte Builds bräuchtest du ein Code-Signing-Zertifikat (ca. 200–400 EUR/Jahr von DigiCert/Sectigo/GlobalSign).

## Projektstruktur

- [Program.cs](Program.cs) — Haupt-Entry, Hotkey-Handling, Typing-Orchestrierung, `TypeMethod`-Enum
- [Native.cs](Native.cs) — Win32 P/Invokes, `SendCharViaScanCode` (Kern der Tipp-Logik)
- [SettingsForm.cs](SettingsForm.cs) + [SettingsForm.Designer.cs](SettingsForm.Designer.cs) — Settings-Dialog
- [HotKeyManager.cs](HotKeyManager.cs) — globale Hotkey-Registrierung
- [Properties/Settings.settings](Properties/Settings.settings) — User-Settings-Schema
- [Properties/AssemblyInfo.cs](Properties/AssemblyInfo.cs) — Versions-Info
