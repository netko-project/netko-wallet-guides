![Netko Wallet Windows install guide](assets/netko-wallet-guide-article-banner.png)

# How to Install Netko Wallet on Windows

Install the Netko .exe package, verify it, and start the node.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For Windows, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

The Windows build of Netko Wallet ships as a single .exe installer. Download netko-wallet-v1.0.0.4-win.exe, check its SHA-256 value, run the setup steps, then launch the wallet and let it sync. Your keys stay in wallet.dat inside the local Netko data folder.

<!-- ARTICLE-BODY-BEGIN -->

## Getting the Windows Installer File
Pick the Windows package from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>. The file name is netko-wallet-v1.0.0.4-win.exe. Save it to your Downloads folder and do not run a copy from a mirror, forum attachment or chat message. If SmartScreen shows a prompt for a fresh unsigned build, confirm the file hash first, then choose More info and Run anyway.

## Running the Installer and First Launch
Open the .exe file and finish the setup steps, then start Netko Wallet from the Start menu. On first launch the wallet writes its data directory under %APPDATA%\Netko\ and creates an empty wallet.dat. Confirm the folder exists, then close the wallet once so you can read the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a> as a cross-check on the file you installed.

## Finishing Wallet Setup on Windows
Reopen the wallet and follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> to encrypt the wallet and read your receiving address. Keep the Netko data directory in place when you install future releases; the installer updates the program files and leaves wallet.dat alone. Make the first offline copy of wallet.dat before any coins arrive.

## Replacing an Older Windows Build
If an older Netko installation is already on the PC, close it, copy wallet.dat to a USB drive, then install the new build. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists all three platform files, so you can confirm you picked the Windows one. Allow outbound traffic on P2P port 25960 in Windows Firewall so the node can find peers.

## FAQ

### Why does Windows show a SmartScreen warning?
A newly built desktop binary can trigger the SmartScreen prompt. Check the SHA-256 hash against the release page before you choose More info and Run anyway.

### Where is my Netko wallet stored on Windows?
The data directory is %APPDATA%\Netko\, which is C:\Users\<Username>\AppData\Roaming\Netko\ on a standard install.

### Can I install Netko Wallet next to an old version?
Close the old wallet first, keep the data directory, and run the new installer. Your wallet.dat stays in the same folder.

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
- [Netko Wallet setup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md)
- [Netko Wallet checksum guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
