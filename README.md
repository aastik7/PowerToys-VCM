# PowerToys with Video Conference Mute (unofficial community build)

> [!IMPORTANT]
> This is an **unofficial** build of [Microsoft PowerToys](https://github.com/microsoft/PowerToys).
> It is **not made, signed or supported by Microsoft**. Please don't report problems with it to the
> Microsoft PowerToys project. Open an issue in this repository instead.

## What this is

Microsoft PowerToys with **Video Conference Mute (VCM)** put back in. Microsoft removed VCM in
PowerToys v0.88 (January 2025, [microsoft/PowerToys#36772](https://github.com/microsoft/PowerToys/pull/36772)).
Apart from the changes listed below, this repository is upstream PowerToys `main` as it was when this build was made.

## How it differs from official PowerToys

- **Video Conference Mute is back**:
  - Hotkeys that work in any app: mute camera and microphone together (default `Win+Shift+Q`), mute only the
    microphone (`Win+Shift+A`), mute only the camera (`Win+Shift+O`), and push-to-talk (`Win+Shift+I`).
  - The on-screen toolbar that shows whether your microphone and camera are muted.
  - The **"PowerToys VideoConference Mute"** virtual camera. It passes your real camera through, and shows a
    blank or custom image while the camera is muted.
  - Its Settings page, its group policy setting (`ConfigureEnabledUtilityVideoConferenceMute`), its Settings
    command-line name, and its Bug Report Tool logs.
- **The runner accepts Settings, Quick Access and other PowerToys parts that aren't Microsoft-signed.**
  - **Upstream:** the runner only talks to a Settings / Quick Access / Settings CLI process that has a Microsoft
    signature (`src/common/interop/pipe_caller_auth.cpp`). Builds like this one can't be Microsoft-signed, so
    upstream Settings would do nothing here.
  - **This build** also accepts a caller that is signed with the same certificate as the runner, or any caller
    when the runner itself is unsigned (as the builds here are).
  - **Still checked:** the caller's folder (`WinUI3Apps` next to the runner), its file name, and that its file
    version matches the runner's. Rejected callers are still logged.
  - **What this means:** with an unsigned build, anything that can replace files in the PowerToys install folder
    can also drive the runner. For a per-user install that folder is writable by your own account.
- **No camera clean-up on start.** Upstream PowerToys removes the VCM camera registration once, on startup. That
  code is not in this build. The installer removes the camera registration only when you uninstall PowerToys,
  not during upgrades.
- **Other changes:**
  - Settings has a "Restart PowerToys as administrator" button on the VCM page.
  - VCM's own virtual camera no longer appears in its "Selected camera" list (a fix to the old VCM code).
  - VCM's welcome (OOBE) page is not restored.
  - The installer includes the 32-bit camera driver, so 32-bit apps can use the virtual camera too.
  - The version number is our own (see below).
- **Based on** upstream `main` at commit
  [`13ce65c1e`](https://github.com/microsoft/PowerToys/commit/13ce65c1e76bf32f82c92095f1dbbade47567526)
  (11 December 2026, after upstream release v0.102.3290). That was the newest upstream commit when this build was
  made (12 December 2026). Upstream changes made after that date are not in this build until it is updated.
- **Version numbers** are this project's own, starting at 0.1.0. They are not comparable with Microsoft's release
  numbers.

## Install

1. If official PowerToys is installed, **uninstall it first** (Windows Settings > Apps). The two can't be
   installed side by side, because they install to the same place under the same installer identity. Your
   PowerToys settings are kept.
2. Download `PowerToysUserSetup-<version>-x64.exe` from this repository's
   [Releases](../../releases) page and run it. It installs for your Windows account only.
3. Windows SmartScreen will warn you, because the installer isn't signed. Choose **More info > Run anyway**.

## Using Video Conference Mute

1. VCM needs PowerToys to **run as administrator**, because it registers a virtual camera. In PowerToys
   Settings go to **General** and turn on **Always run as administrator**, then click
   **Restart PowerToys as administrator**. (The VCM page has the same restart button.)
2. Open **Video Conference Mute** in Settings and turn it on.
3. In Zoom, Teams, Google Meet or any other app, pick **"PowerToys VideoConference Mute"** as the camera.
   The camera hotkeys only work in apps that use this camera. The microphone hotkeys mute your microphone
   in every app.

## Known issues and limits

- **No signature.** Builds aren't code-signed, so SmartScreen warns about the installer, and the relaxed signature
  check described above applies.
- **Only per-user x64 installers** are published for now. There are no machine-wide or ARM64 builds.
- **Updates point to official PowerToys.** The built-in update check still looks at Microsoft's releases, so
  PowerToys may offer to update to the official version. **Installing that update replaces this build and
  removes VCM.** Turn off automatic update downloads in Settings > General if you want to avoid that.
- **The virtual camera is DirectShow-based**, like the original VCM. Apps that only use the newer Windows camera
  APIs (for example the Windows Camera app) may not list it.
- **VCM itself is unchanged** from the version Microsoft removed in v0.88, apart from the fixes above, and it
  has had far less testing than the rest of PowerToys.
- **Telemetry** code is the same as upstream's. You can turn diagnostic data off in Settings > General.

## License and credit

- **License:** PowerToys is licensed under the [MIT License](LICENSE), and so is this build. The LICENSE file is
  unchanged.
- **Credit:** all credit for PowerToys, including Video Conference Mute, goes to Microsoft and the PowerToys
  contributors.
- **Trademarks:** "Microsoft" and "PowerToys" are trademarks of Microsoft Corporation. This project is not
  affiliated with, endorsed by or sponsored by Microsoft.

---

# Upstream PowerToys README

The rest of this file is Microsoft's original PowerToys README, unchanged. Its download and installation
instructions are for official PowerToys, not for this build.

<p align="center">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="./doc/images/readme/pt-hero.light.png" />
      <img src="./doc/images/readme/pt-hero.dark.png" />
  </picture>
</p>
<h1 align="center">
  <span>Microsoft PowerToys</span>
</h1>
<p align="center">
  <span align="center">Microsoft PowerToys is a collection of utilities that help you customize Windows and streamline everyday tasks.</span>
</p>
<h3 align="center">
  <a href="#-installation">Installation</a>
  <span> · </span>
  <a href="https://aka.ms/powertoys-docs">Documentation</a>
  <span> · </span>
  <a href="https://aka.ms/powertoys-releaseblog">Blog</a>
  <span> · </span>
  <a href="#-whats-new">Release notes</a>
</h3>

## 🔨 Utilities

PowerToys includes over 30 utilities to help you customize and optimize your Windows experience:

|   |   |   |
| --- | --- | --- |
| [<img src="doc/images/icons/AdvancedPaste.svg" alt="Advanced Paste icon" height="16"> Advanced Paste](https://aka.ms/PowerToysOverview_AdvancedPaste) | [<img src="doc/images/icons/Always%20On%20Top.svg" alt="Always on Top icon" height="16"> Always on Top](https://aka.ms/PowerToysOverview_AoT) | [<img src="doc/images/icons/Awake.svg" alt="Awake icon" height="16"> Awake](https://aka.ms/PowerToysOverview_Awake) |
| [<img src="doc/images/icons/Color%20Picker.svg" alt="Color Picker icon" height="16"> Color Picker](https://aka.ms/PowerToysOverview_ColorPicker) | [<img src="doc/images/icons/Command%20Not%20Found.svg" alt="Command Not Found icon" height="16"> Command Not Found](https://aka.ms/PowerToysOverview_CmdNotFound) | [<img src="doc/images/icons/Command Palette.svg" alt="Command Palette icon" height="16"> Command Palette](https://aka.ms/PowerToysOverview_CmdPal) |
| [<img src="doc/images/icons/Crop%20And%20Lock.svg" alt="Crop and Lock icon" height="16"> Crop And Lock](https://aka.ms/PowerToysOverview_CropAndLock) | [<img src="doc/images/icons/Environment%20Manager.svg" alt="Environment Variables icon" height="16"> Environment Variables](https://aka.ms/PowerToysOverview_EnvironmentVariables) | [<img src="doc/images/icons/FancyZones.svg" alt="FancyZones icon" height="16"> FancyZones](https://aka.ms/PowerToysOverview_FancyZones) |
| [<img src="doc/images/icons/File%20Explorer%20Preview.svg" alt="File Explorer Add-ons icon" height="16"> File Explorer Add-ons](https://aka.ms/PowerToysOverview_FileExplorerAddOns) | [<img src="doc/images/icons/File%20Locksmith.svg" alt="File Locksmith icon" height="16"> File Locksmith](https://aka.ms/PowerToysOverview_FileLocksmith) | [<img src="doc/images/icons/GrabAndMove.svg" alt="Grab And Move icon" height="16"> Grab And Move](https://aka.ms/PowerToysOverview_GrabAndMove) |
| [<img src="doc/images/icons/Host%20File%20Editor.svg" alt="Hosts File Editor icon" height="16"> Hosts File Editor](https://aka.ms/PowerToysOverview_HostsFileEditor) | [<img src="doc/images/icons/Image%20Resizer.svg" alt="Image Resizer icon" height="16"> Image Resizer](https://aka.ms/PowerToysOverview_ImageResizer) | [<img src="doc/images/icons/Keyboard%20Manager.svg" alt="Keyboard Manager icon" height="16"> Keyboard Manager](https://aka.ms/PowerToysOverview_KeyboardManager) |
| [<img src="doc/images/icons/Light Switch.svg" alt="Light Switch icon" height="16"> Light Switch](https://aka.ms/PowerToysOverview_LightSwitch) | [<img src="doc/images/icons/Find My Mouse.svg" alt="Mouse Utilities icon" height="16"> Mouse Utilities](https://aka.ms/PowerToysOverview_MouseUtilities) | [<img src="doc/images/icons/MouseWithoutBorders.svg" alt="Mouse Without Borders icon" height="16"> Mouse Without Borders](https://aka.ms/PowerToysOverview_MouseWithoutBorders) |
| [<img src="doc/images/icons/NewPlus.svg" alt="New+ icon" height="16"> New+](https://aka.ms/PowerToysOverview_NewPlus) | [<img src="doc/images/icons/Peek.svg" alt="Peek icon" height="16"> Peek](https://aka.ms/PowerToysOverview_Peek) | [<img src="doc/images/icons/PowerDisplay.svg" alt="PowerDisplay icon" height="16"> PowerDisplay](https://aka.ms/PowerToysOverview_PowerDisplay) |
| [<img src="doc/images/icons/PowerRename.svg" alt="PowerRename icon" height="16"> PowerRename](https://aka.ms/PowerToysOverview_PowerRename) | [<img src="doc/images/icons/PowerToys%20Run.svg" alt="PowerToys Run icon" height="16"> PowerToys Run](https://aka.ms/PowerToysOverview_PowerToysRun) | [<img src="doc/images/icons/PowerAccent.svg" alt="Quick Accent icon" height="16"> Quick Accent](https://aka.ms/PowerToysOverview_QuickAccent) |
| [<img src="doc/images/icons/Registry%20Preview.svg" alt="Registry Preview icon" height="16"> Registry Preview](https://aka.ms/PowerToysOverview_RegistryPreview) | [<img src="doc/images/icons/MeasureTool.svg" alt="Screen Ruler icon" height="16"> Screen Ruler](https://aka.ms/PowerToysOverview_ScreenRuler) | [<img src="doc/images/icons/Shortcut%20Guide.svg" alt="Shortcut Guide icon" height="16"> Shortcut Guide](https://aka.ms/PowerToysOverview_ShortcutGuide) |
| [<img src="doc/images/icons/PowerOCR.svg" alt="Text Extractor icon" height="16"> Text Extractor](https://aka.ms/PowerToysOverview_TextExtractor) | [<img src="doc/images/icons/WindowHopper.svg" alt="Window Hopper icon" height="16"> Window Hopper](https://aka.ms/PowerToysOverview_WindowHopper) | [<img src="doc/images/icons/Workspaces.svg" alt="Workspaces icon" height="16"> Workspaces](https://aka.ms/PowerToysOverview_Workspaces) |
| [<img src="doc/images/icons/ZoomIt.svg" alt="ZoomIt icon" height="16"> ZoomIt](https://aka.ms/PowerToysOverview_ZoomIt) |   |   |

## 📦 Installation

For detailed installation instructions and system requirements, visit the [installation docs](https://learn.microsoft.com/windows/powertoys/install).

But to get started quickly, choose one of the installation methods below:
<br/><br/>
<details open>
<summary><strong>Download the .exe file from GitHub</strong></summary>
<br/>

Go to the [PowerToys GitHub releases](https://aka.ms/installPowerToys), scroll down and select **Assets** to reveal the installation files, and choose the one that matches your architecture and install scope. For most devices, that would be _x64 per-user_.

</details>

<details>
<summary><strong>Microsoft Store</strong></summary>
<br/>
You can easily install PowerToys from the Microsoft Store:
<p>
  <a style="text-decoration:none" href="https://aka.ms/getPowertoys">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="doc/images/readme/StoreBadge-dark.png" width="148" />
      <img src="doc/images/readme/StoreBadge-light.png" width="148" />
  </picture></a>
</p>
</details>

<details>
<summary><strong>WinGet</strong></summary>
<br/>
Download PowerToys from [WinGet](https://github.com/microsoft/winget-cli#installing-the-client). Updating PowerToys via winget will respect the current PowerToys installation scope. To install PowerToys, run the following command from the command line / PowerShell:

- User scope installer (default)

```powershell
winget install Microsoft.PowerToys -s winget
```

- Machine-wide scope installer

```powershell
winget install --scope machine Microsoft.PowerToys -s winget
```
</details>

<details>
<summary><strong>Other methods</strong></summary>
<br/>
There are [community driven install methods](https://learn.microsoft.com/windows/powertoys/install#community-driven-install-tools) such as Chocolatey and Scoop. If these are your preferred install solutions, you can find the install instructions there.
</details>

## ✨ What's new?

[![What's new image](doc/images/readme/Release-Banner.png)](https://github.com/microsoft/PowerToys/releases)

To see what's new, check out the [release notes](https://github.com/microsoft/PowerToys/releases/).

## 🛣️ Roadmap

For [v0.103][github-next-release-work], we're working on a new Awake flyout, improving Screen Ruler, and continuing to modernize more utilities with WinUI 3.

## ❤️ PowerToys Community

The PowerToys team is extremely grateful to have the [support of an amazing active community][community-link]. The work you do is incredibly important. PowerToys wouldn't be nearly what it is today without your help filing bugs, updating documentation, guiding the design, or writing features. We want to say thank you and take time to recognize your work. Your contributions and feedback improve PowerToys month after month!

## Contributing

This project welcomes contributions of all types. Besides coding features / bug fixes, other ways to assist include spec writing, design, documentation, and finding bugs. We are excited to work with the power user community to build a set of tools for helping you get the most out of Windows. We ask that **before you start work on a feature that you would like to contribute**, please read our [Contributor's Guide](CONTRIBUTING.md). We would be happy to work with you to figure out the best approach, provide guidance and mentorship throughout feature development, and help avoid any wasted or duplicate effort. Most contributions require you to agree to a [Contributor License Agreement (CLA)][oss-CLA] declaring that you grant us the rights to use your contribution and that you have permission to do so. For guidance on developing for PowerToys, please read the [developer docs](./doc/devdocs) for a detailed breakdown. This includes how to setup your computer to compile.

## Code of conduct

This project has adopted the [Microsoft Open Source Code of Conduct][oss-conduct-code].

## Privacy statement

The application logs basic diagnostic data (telemetry). For more privacy information and what we collect, see our [PowerToys Data and Privacy documentation](https://aka.ms/powertoys-data-and-privacy-documentation).

[oss-CLA]: https://cla.opensource.microsoft.com
[oss-conduct-code]: CODE_OF_CONDUCT.md
[community-link]: COMMUNITY.md
[github-next-release-work]: https://github.com/microsoft/PowerToys/milestone/47
