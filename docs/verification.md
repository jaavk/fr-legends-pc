# Verify the Windows download

## Windows build 2 ? single EXE

Download **FR-Legends-PC.exe** from Releases. In PowerShell, open its download folder and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\FR-Legends-PC.exe'
```

The expected SHA-256 digest is:

```text
4820e75c351e8eefc5ef20a1e26ca418ff1f45a57e6e09862bbd6a992ac84c9f
```

The executable is unsigned. Its release includes **SHA256SUMS.txt** for the download and **WINDOWS-FILES.sha256** for the embedded build. The automated check verifies both before scanning the launcher and the extracted files with ClamAV. A matching hash identifies the published bytes. An antivirus scan can miss unrecognized threats.

The single-file build passed the game's local Windows smoke test in a folder containing only the downloaded-format executable. The test reached the garage and track and passed the drift, camera and pause checks.

[View public release scan runs](https://github.com/jaavk/fr-legends-pc/actions/workflows/scan.yml)

## Windows build 1 ? ZIP

The original ZIP and its checksums remain in the [build 1 release](https://github.com/jaavk/fr-legends-pc/releases/tag/windows-build-1). ClamAV scanned the 161 extracted files and reported zero detections. [Build 1 scan log](https://github.com/jaavk/fr-legends-pc/actions/runs/47170426477)
