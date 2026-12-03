# FR Legends PC

Windows launcher for FR Legends. With the matching game runtime installed, choose a car in the garage, pick a track, and start a practice run or a 120-second Timed Drift session.

## Run on Windows

1. Download [FR Legends.exe](./FR%20Legends.exe).
2. Place it beside the `Runtime` folder from your matching Windows build. This repository contains only the launcher. Playing requires the complete runtime, including `Runtime/FRLegendsUnity.exe` and its data files.
3. Double-click **FR Legends.exe**. From **Home**, choose **Practice** or **Timed Drift**, select a track, then choose **Drive**.

## Driving controls

| Action | Keyboard or mouse |
| --- | --- |
| Accelerate / brake | W / S or Up / Down |
| Steer | A / D or Left / Right |
| Handbrake | Space |
| Shift down / up in manual mode | Q / E |
| Change camera | C |
| Orbit / zoom | Right-drag / scroll |
| Reset to track start | R |
| Pause / resume | Esc |

## Verify the launcher

Run `Get-FileHash -Algorithm SHA256 '.\FR Legends.exe'` in PowerShell from the download folder. The expected SHA-256 hash is:

```text
95ec7e2e349d7a6524a2ec64b6136ce21b1bc5283696b9d7234d32c46250048c
```
