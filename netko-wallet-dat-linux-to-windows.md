![Netko wallet.dat Linux to Windows guide](assets/netko-wallet-guide-article-banner.png)

# Moving Netko wallet.dat from Linux to Windows

Copy the keys, match the new path, and sync on Windows.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To run your wallet on Windows, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Close Netko Wallet on Linux and copy ~/.netko/wallet.dat to a safe drive. Install the current Windows release, open it once, close it, then place the file in %APPDATA%\Netko\wallet.dat. Start the wallet and let it sync and rescan. The same file works on both systems because the keys are not tied to the operating system.

<!-- ARTICLE-BODY-BEGIN -->

## Copying wallet.dat from the Linux Data Folder
Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> on both machines. On Linux, close the wallet and copy ~/.netko/wallet.dat to an encrypted USB drive. Do not copy blocks or chainstate; they are large and rebuilt on Windows during sync. Keep a second copy untouched until the Windows wallet shows the expected balance.

## Placing the File in the Windows Data Folder
Install the Windows release with the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-linux-install.md">Netko Wallet Linux install guide</a> as a cross-check on how the original setup was built. On Windows, launch the wallet once so it creates %APPDATA%\Netko\, then close it. Copy the drive's wallet.dat into that folder, replacing any new empty file. Unlock with the passphrase you used on Linux if the file was encrypted.

## Syncing and Checking the Balance on Windows
Open the wallet and let the node reach the current tip. The balance and history return after the rescan completes. Create a fresh offline copy from File, then Backup Wallet with the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a>.

If a passphrase prompt stops you, work through the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> before you change anything.

## FAQ

### Does wallet.dat work across operating systems?
Yes. The file is the same on Linux, Windows and macOS.

### Should I copy the whole .netko folder?
No. Copy wallet.dat and netko.conf only, then let the chain sync again.

### What if Windows shows an empty wallet?
The file is in the wrong folder or the node is still syncing. Check the path and wait for the tip.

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
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Netko Wallet restore guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md)
- [Netko Wallet Linux install guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-linux-install.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
