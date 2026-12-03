# Verify the Windows download

The first packaged Windows release contains 161 files. Each archived file was compared byte-for-byte by SHA-256 with its counterpart in the Windows build. The launcher and game player are unsigned. Windows cannot use an Authenticode signature to verify their publisher.

## Check the ZIP before extracting

Download **FR-Legends-PC-Windows.zip** and **SHA256SUMS.txt** from the same release. Open PowerShell in your Downloads folder and run:

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\FR-Legends-PC-Windows.zip').Hash
Get-Content -LiteralPath '.\SHA256SUMS.txt'
```

Compare the 64 hexadecimal characters. Uppercase and lowercase are equivalent. For **Windows build 1**, the archive digest is:

```text
66665675cd320fc558203b823a4f154c174077b55b5fdd50346c48d3b9ec6974
```

**WINDOWS-FILES.sha256** lists a digest and relative path for every file inside the ZIP. A matching digest confirms you have the published bytes. Antivirus results address a different question: whether the scanner recognized a threat in those bytes.

## Antivirus evidence

The release workflow downloads the published ZIP, verifies its digest, extracts it, checks the file manifest and scans the extracted directory with ClamAV. The public log records the scanner image digest, engine and signature database version, scan counts and outcome. Look for a completed scan and review its summary. A scan can miss new or unrecognized threats.

[View release scan runs](https://github.com/jaavk/fr-legends-pc/actions/workflows/scan.yml)

ClamAV 1.5.5 (signature database 28196) scanned all 161 extracted files in Windows build 1 and reported **0 infected files**. [View the completed scan](https://github.com/jaavk/fr-legends-pc/actions/runs/47170426477)
