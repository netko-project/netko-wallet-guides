![Netko Wallet macOS install guide](assets/netko-wallet-guide-article-banner.png)

# How to Install Netko Wallet on macOS

Open the Netko disk image, move the app, and pass Gatekeeper.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For macOS, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

The macOS package is a .dmg disk image named netko-wallet-v1.0.0.4-macos.dmg. Open it, drag Netko Wallet into Applications, and approve the first launch in Privacy and Security. The wallet then creates its data folder under ~/Library/Application Support/Netko/ and syncs the Netko chain.

<!-- ARTICLE-BODY-BEGIN -->

## Downloading and Mounting the macOS Disk Image
Get the macOS file from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>. Double-click the .dmg, drag Netko Wallet into Applications, and eject the mounted image.

Before the first start, compare the disk image hash with the release page and check your system using the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md">Netko Wallet requirements guide</a>.

## Getting Past the Gatekeeper Prompt
When macOS says it cannot check the app for malicious software, open System Settings, go to Privacy and Security, and choose Open Anyway for Netko Wallet. If the window still refuses to launch, work through the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-wont-open.md">Netko Wallet macOS launch fix</a> step by step. Confirm the file came from the official release before you approve the app.

## Setting Up the Wallet on macOS
At first launch the wallet creates its data directory and an empty wallet.dat. Encrypt the wallet, store the passphrase offline, and keep the disk image or the release link for future updates. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> shows how the macOS file compares with the Windows and Linux packages, so you can share the right link with another computer.

## Keeping the macOS Data Folder Safe
Close the wallet completely before you copy wallet.dat from ~/Library/Application Support/Netko/. Use File, then Backup Wallet inside the app, or make a manual copy to an encrypted external drive. Updates replace the application in Applications and keep the data folder intact.

## FAQ

### Do I need to disable Gatekeeper?
No. Use Privacy and Security, then Open Anyway for Netko Wallet after you verify the hash.

### Where does the macOS wallet keep wallet.dat?
In ~/Library/Application Support/Netko/. Open that folder only when the wallet is closed.

### Can I run the Windows installer on macOS?
No. Use the .dmg package for macOS.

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
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet macOS launch fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-wont-open.md)
- [Netko Wallet system requirements](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
