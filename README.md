# FR Legends PC

FR Legends PC brings the Android drifting game FR Legends to Windows. Pick a car, fit it out in the garage, then take it onto a circuit to practice holding a slide or put together a scoring run against the clock. The download runs directly on Windows and includes everything needed for local play.

**[Download the Windows ZIP](https://github.com/jaavk/fr-legends-pc/releases/latest/download/FR-Legends-PC-Windows.zip)** · [Release notes](https://github.com/jaavk/fr-legends-pc/releases/latest) · [File verification and scan results](docs/verification.md)

## From Android to Windows

The port starts with the cars, tracks and garage catalog from **FR Legends 0.4.9 on Android**. The Windows project imports the vehicle and circuit assets into Unity. It also uses the Android garage thumbnails and part compatibility lists, so selecting a different car changes which bumpers, body kits and other parts you can fit. The catalog spans **24 cars, 107 body kits and 22 tracks**.

On PC, the launcher starts a standalone Windows player built with **Unity 6000.6.11f1**. It loads the game data from the included Runtime folder. You can go straight from extracting the ZIP to driving, without installing an Android emulator, copying an APK or connecting a phone.

### How it drives on PC

The port reconstructs car handling and drift scoring for the Windows player. Its suspension and collision behavior follow the Android game's rules for how the body pitches, rolls and reacts to a hit. Scrape a wall and the panels near the impact pick up damage. A hard enough hit can detach a bumper or spoiler. Leaving the track repairs the car for the next run.

The desktop chase camera follows the direction of the slide and keeps the horizon level on banked corners. Right-drag to look around the car, then release while moving to let the view settle behind it. Press **C** once from chase view for the Android-style driver camera that follows head movement, or again for a forward-facing cockpit view. Keyboard, analog gamepad controls and Logitech G923 wheel inputs all work with the Windows player.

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
- **Free Run** supports joining compatible Android-hosted rooms from **Play → Multiplayer**. Select the host's region and join by listing or code. Other drivers see the car equipped in your Windows garage, including its paint, parts and stance. Room chat opens with **T**. Online features depend on the game service. This release has no new live multiplayer test.
- Hosting, online battles, AI battles, livery editing and the shop economy are unfinished. Gymkhana 1 and GunSai Short lack online starting grids in this build.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Launcher says it could not start the game | Open the extracted folder and look for `Runtime/FRLegendsUnity.exe`. Extract the complete release ZIP again if it is missing. |
| Downloaded ZIP has no Runtime folder | Choose **FR-Legends-PC-Windows.zip** in the release's Assets section. |
| Controller drifts at rest | Increase the steering dead zone in **Settings → Control**. |
| A Free Run room cannot be joined | Check the region, whether the room allows mid-session entry, and whether its track has a supported online grid. |

For a damaged download or a security warning, compare its SHA-256 digest and review the scan evidence before opening the program. [Verification guide](docs/verification.md)
