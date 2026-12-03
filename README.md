# FR Legends PC

A Windows build of FR Legends with a customizable garage, practice sessions and 120-second Timed Drift runs. The build uses the FR Legends 0.4.9 catalog of 24 cars, 107 body kits and 22 tracks. Handling and scoring are reconstructions.

**[Download the Windows ZIP](https://github.com/jaavk/fr-legends-pc/releases/latest/download/FR-Legends-PC-Windows.zip)** · [Release notes](https://github.com/jaavk/fr-legends-pc/releases/latest) · [File verification and scan results](docs/verification.md)

## Start driving

1. Download **FR-Legends-PC-Windows.zip** from Releases. Choose **Extract All** in Windows Explorer.
2. Open the extracted folder and double-click **FR Legends.exe**. Keep the entire **Runtime** folder next to it whenever you move the game.
3. For a first run, choose **Practice**, pick a track, then select **Drive**. Press **Space** for the handbrake and **R** to return to the track start.

The ZIP includes the launcher, Unity player, Mono runtime and game data. The small EXE at the top of this repository is the launcher alone.

## In the garage

Choose **Garage**, browse the cars and select **Next** to open the selected model's catalog. Compatible parts vary by car. Paint, fitted parts, powertrain choices and stance are saved per car. Adjustable dampers unlock ride-height options. Right-drag to inspect a change and use the wheel to zoom.

## Driving controls

| Action | Keyboard or mouse | Xbox-style gamepad |
| --- | --- | --- |
| Steer | A / D or Left / Right | Left stick |
| Accelerate / brake | W / S or Up / Down | RT / LT |
| Handbrake | Space | A |
| Shift down / up in manual mode | Q / E | LB / RB |
| Change camera | C | Y |
| Look around | Right-drag | Right stick |
| Reset to track start | R | Press right stick |
| Pause or resume | Esc | Menu |

Release the brake and press it again to reverse from a stop. Scroll to adjust the chase camera and middle-click to restore its framing. **F11** toggles fullscreen. In menus, use arrow keys and **Enter**, or the gamepad D-pad and **A**. **Esc** or gamepad **B** goes back.

Under **Settings → Control**, the steering dead zone defaults to 8% and can be adjusted from 0% to 25%. The build also supports Logitech G923 steering, pedals and paddle inputs. TRUEFORCE motor effects are unfinished.

## Modes and current limits

- **Practice** gives you time to learn a track. **Timed Drift** gives you two minutes to score.
- **Free Run** supports joining compatible Android-hosted rooms from **Play → Multiplayer**. Select the host's region and join by listing or code. Room chat opens with **T**. Online features depend on the game service. This release has no new live multiplayer test.
- Hosting, online battles, AI battles, livery editing and the shop economy are unfinished. Gymkhana 1 and GunSai Short lack online starting grids in this build.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Launcher says it could not start the game | Open the extracted folder and look for `Runtime/FRLegendsUnity.exe`. Extract the complete release ZIP again if it is missing. |
| Downloaded ZIP has no Runtime folder | Choose **FR-Legends-PC-Windows.zip** in the release's Assets section. |
| Controller drifts at rest | Increase the steering dead zone in **Settings → Control**. |
| A Free Run room cannot be joined | Check the region, whether the room allows mid-session entry, and whether its track has a supported online grid. |

For a damaged download or a security warning, compare its SHA-256 digest and review the scan evidence before opening the program. [Verification guide](docs/verification.md)
