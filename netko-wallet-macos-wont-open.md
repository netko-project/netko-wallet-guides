![Netko Wallet macOS launch fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Won't Open on macOS: Fix Security Blocks

Clear Gatekeeper, confirm the hash, and launch the app.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


On macOS, <a href="https://github.com/netko-project/netko-wallet/releases/latest">get the current Netko Wallet release</a> before you retry.

When macOS blocks Netko Wallet, the system is holding the app for a security check, not reporting damage. Open System Settings, go to Privacy and Security, and choose Open Anyway for Netko Wallet. Confirm the disk image hash matches the release page first, then launch the app and let the wallet create its data folder.

<!-- ARTICLE-BODY-BEGIN -->

## Reading the macOS Security Message
The message "Apple cannot check it for malicious software" appears for newly built apps that Gatekeeper has not seen before. Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so you have a fresh disk image.

Then check the file with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum verification</a> and compare the SHA-256 value on the release page with the file on disk.

## Approving Netko Wallet in Privacy and Security
After the first blocked launch, open System Settings, select Privacy and Security, and scroll to the Security section. Click Open Anyway next to the Netko Wallet message, confirm with your password, and launch the app again. Repeat the approval only once for this build. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-install.md">Netko Wallet macOS install steps</a> explain how to drag the app from the disk image before this step.

## When the App Still Refuses to Start
Remove the old app from Applications, eject the disk image, and repeat the install from the current .dmg. Make sure the app runs from Applications, not from inside the mounted image. If your system also runs antivirus software, read the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-a-virus.md">Netko Wallet antivirus explainer</a> to separate a heuristic warning from a real file problem.

## Checking Your macOS Version and Folder Access
Netko Wallet needs macOS 12 or later. Check the system version in About This Mac, then confirm free disk space for the Netko chain. After the app opens, the wallet writes to ~/Library/Application Support/Netko/. Grant Full Disk Access only if a backup tool blocks that folder, never to run the wallet itself.

## FAQ

### Why does macOS say the app cannot be checked?
Gatekeeper has not seen this build before. Use Open Anyway in Privacy and Security after you verify the file hash.

### Do I need to reinstall macOS?
No. The block is a per-app approval, not a system fault.

### What if Open Anyway is missing?
Launch the app once from Applications, then open Privacy and Security again. The button appears after the first blocked attempt.

<!-- ARTICLE-BODY-END -->

## How to install Netko Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe">netko-wallet-v1.0.0.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg">netko-wallet-v1.0.0.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip && unzip -o app.zip && chmod +x netko-qt && ./netko-qt
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip">netko-wallet-v1.0.0.4-linux.zip</a>.
2. Extract the archive.
3. Run `netko-qt`.

Check the download: run the command below and compare the result with `d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da`.

```bash
sha256sum app.zip
```


## Related guides
- [Netko Wallet macOS install steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-install.md)
- [Netko Wallet checksum verification](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet antivirus explainer](https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-a-virus.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
