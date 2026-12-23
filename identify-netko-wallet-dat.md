![Netko wallet.dat identification guide](assets/netko-wallet-guide-article-banner.png)

# How to Identify the Real Netko wallet.dat File

Find wallet.dat by folder, name, and behavior, not by opening it.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To restore or back up the file, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A real Netko wallet.dat file is named exactly wallet.dat and sits in the Netko data directory on your computer. On Windows that is %APPDATA%\Netko\, on macOS ~/Library/Application Support/Netko\, and on Linux ~/.netko/. Never open wallet.dat in a text editor or rename it while the wallet runs.

<!-- ARTICLE-BODY-BEGIN -->

## Checking the Folder Path First
Look in the data directory created by the wallet, not in Downloads or Documents. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and open the wallet once if the folder is missing; it creates the directory on first launch. The folder also holds netko.conf, peers.dat, and the blocks and chainstate folders, which helps you confirm you found the right place.

## Telling wallet.dat Apart from Other Files
wallet.dat has no extension and no readable text inside; opening it in an editor only risks damage. File size is usually tens to a few hundred kilobytes, while blocks and chainstate are large folders. A file named wallet.dat.bak, wallet.dat.2024 or wallet.dat.old is a copy someone made earlier. Test it by following the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> on a spare machine, or keep it untouched until you need it.

## Copying the File Between Computers
When you move a wallet to another computer, match the backup to the system folder it belongs in. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md">Netko wallet.dat Linux and Windows guide</a> covers the exact destination paths and the order of steps. Keep one clean copy on an offline drive before you move anything.

For the wider picture of what the file controls, read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">Netko Wallet explainer</a>.

## FAQ

### Can I rename wallet.dat?
Keep the name wallet.dat for the live file. Renaming a backup is fine as long as you restore it under the original name.

### Is a bigger wallet.dat better?
No. Size depends on how many keys have been used. A small file can hold a full balance.

### What if I have several wallet.dat files?
Use the newest one from the Netko data folder and test it with the current release.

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
- [Netko Wallet restore guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md)
- [Netko wallet.dat Linux and Windows guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md)
- [Netko Wallet explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
