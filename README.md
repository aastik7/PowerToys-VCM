# PowerToys with Video Conference Mute

<img align="right" width="300" src="doc/images/overview/VideoConference_large.png" alt="The Video Conference Mute toolbar showing microphone and camera status">

Press **Win + Shift + Q** to mute your microphone and camera together, even when another window has focus. A floating toolbar shows which devices are live.

Microsoft [removed Video Conference Mute in PowerToys 0.88.0](https://learn.microsoft.com/en-us/previous-versions/windows/powertoys/video-conference-mute). This unofficial Windows project brings that utility back into a newer PowerToys codebase.

**[Review the changes](https://github.com/aastik7/PowerToys-VCM/compare/13ce65c1e76bf32f82c92095f1dbbade47567526...main)** · [Browse the module](src/modules/videoconference) · [Microsoft PowerToys](https://github.com/microsoft/PowerToys)

<br clear="right">

> [!WARNING]
> **Experimental, unsigned installer.** Camera registration requires administrator privileges. This build relaxes the runner’s signature checks. Review the [security implications](#security-and-compatibility) before testing on Windows.

**[Download PowerToys VCM 0.1.0 for Windows x64](https://github.com/aastik7/PowerToys-VCM/releases/download/v0.1.0-vcm/PowerToysUserSetup-0.1.0-x64.exe)** (348 MB) · [Release notes and SHA-256](https://github.com/aastik7/PowerToys-VCM/releases/tag/v0.1.0-vcm)

The per-user installer upgrades VCM 0.0.1 in place. If you have official PowerToys installed, uninstall it first. The two versions share the same installation location.

## What changed from Microsoft PowerToys?

The comparison starts at [Microsoft commit `13ce65c1e`](https://github.com/microsoft/PowerToys/commit/13ce65c1e76bf32f82c92095f1dbbade47567526) from December 11, 2026. Later Microsoft updates fall outside this comparison. The local version number, `0.1.0`, follows a separate release sequence.

| Area | Microsoft at the base commit | PowerToys-VCM |
| --- | --- | --- |
| [Runner](src/runner/main.cpp) | Cleans up old virtual camera registrations on elevated startup | Loads VCM as an optional module, disabled by default |
| [Audio and video](src/modules/videoconference) | VCM is absent | Restores global shortcuts, a status toolbar and a DirectShow virtual camera with a blank or custom mute image |
| [Settings](src/settings-ui/Settings.UI/SettingsXAML/Views/VideoConference.xaml) | No VCM settings page | Adds camera selection, shortcut controls and an administrator restart prompt. Excludes the virtual camera from its own input list |
| [Administration](src/gpo/assets/PowerToys.admx) | No VCM policy | Restores the `ConfigureEnabledUtilityVideoConferenceMute` policy, CLI integration and diagnostic logging |
| [Installer](installer/PowerToysSetupVNext/VideoConference.wxs) | Omits VCM assets | Packages the mute image and 32-bit camera filter for x64 installs. Keeps registration across upgrades and removes it on uninstall |
| [Runner communication](src/common/interop/pipe_caller_auth.cpp) | Requires Microsoft-signed callers for protected release-build operations | Also accepts matching signers and relaxes signature checks when the runner is unsigned |

## Try the shortcuts

After installation on a Windows test machine, open **PowerToys Settings → Video Conference Mute**. Use the administrator restart prompt, enable the module and select your physical camera. In each conferencing app, choose **PowerToys VideoConference Mute** as the camera.

| Default shortcut | Action |
| --- | --- |
| <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> | Toggle the microphone and camera together |
| <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> | Toggle the microphone |
| <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Toggle the camera |
| <kbd>Win</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> | Hold to speak while muted. Enable **Push to reverse** for temporary mute while speaking |

**Check your video preview before joining a call.** Camera mute changes the image sent through the virtual camera. An app using the physical camera directly can still see its feed. Some apps cannot select DirectShow cameras.

## Security and compatibility

- **Unsigned builds.** The runner still checks the caller’s directory, file name and version. If it detects no embedded signer on itself, it accepts callers without verifying their signatures. A process that can replace files in a per-user installation could then send commands to an elevated runner. Use an isolated test environment.
- **Installation.** This project shares the official installer identity and install location. Plan for one installation at a time.
- **Updates.** The updater still checks Microsoft’s releases. Installing an official update replaces this build and removes VCM.

## Build from source

Start with the [Windows development setup](doc/devdocs/readme.md) and [build guide](tools/build/BUILD-GUIDELINES.md). For an x64 per-user installer, run the following from the repository root in PowerShell.

```powershell
.\tools\build\build-installer.ps1 -Platform x64 -Configuration Release -PerUser true
```

The [packaging script](tools/build/build-installer.ps1) also builds the Win32 camera filter for 32-bit conferencing apps. A successful build alone does not verify camera behavior. Test mute, unmute and push-to-talk with a second participant before relying on them.

## Project history and license

Maintained by [aastik7](https://github.com/aastik7). The public commits import a collaborative, AI-assisted restoration of Microsoft’s original utility. Microsoft and the PowerToys contributors created PowerToys and Video Conference Mute. This independent project has no Microsoft affiliation or endorsement.

PowerToys and this adaptation use the [MIT license](LICENSE). See [third-party notices](NOTICE.md) and [data and privacy information](DATA_AND_PRIVACY.md). Please report issues specific to this version [here](https://github.com/aastik7/PowerToys-VCM/issues).
