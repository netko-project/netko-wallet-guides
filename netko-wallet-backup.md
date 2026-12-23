![Netko Wallet backup guide](assets/netko-wallet-guide-article-banner.png)

# How to Back Up Netko Wallet and wallet.dat

Save encrypted copies of your keys to offline drives.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


Before the first backup, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet stores your keys in a single wallet.dat file inside the data directory. Use File, then Backup Wallet to save a copy, or close the wallet and copy wallet.dat manually. Encrypt the wallet first, keep two copies on separate drives, and refresh the backup after you create new addresses.

<!-- ARTICLE-BODY-BEGIN -->

## Where Netko Wallet Keeps wallet.dat
Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so the backup menu matches this guide. The data directory is %APPDATA%\Netko\ on Windows, ~/Library/Application Support/Netko/ on macOS, and ~/.netko/ on Linux. Inside that folder, wallet.dat holds your private keys, transaction records and labels. It has no file extension, so back up the whole file with its exact name.

## Making a Backup Inside the Wallet
Open Netko Wallet and choose File, then Backup Wallet. Pick a folder outside the data directory, such as an encrypted external drive, and save the file. The wallet writes a dated copy you can move anywhere. Unlock the wallet only when you need to send coins; a backup works while the wallet is locked. If you already added a passphrase, see the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a> to confirm the file is protected.

## Making a Manual Copy While the Wallet Is Closed
Close the wallet completely, open the data directory, and copy wallet.dat to two drives you control. A manual copy is the cleanest option before an upgrade or a resync. Follow the check list:
1. Close the wallet and confirm the process has ended.
2. Copy wallet.dat without renaming or editing it.
3. Store one copy offline and one in a separate location.
4. Never store a copy in email, cloud notes or a public folder.

## Storing Copies Safely and Refreshing Them
Treat wallet.dat like cash: anyone with the file and your passphrase can move your coins. Keep the passphrase in a separate place from every copy. When you restore, follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore steps</a> and test the copy before you delete older backups.

Moving keys between computers takes the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md">Netko wallet.dat migration guide</a>.

## FAQ

### Is wallet.dat enough to recover my coins?
Yes. The keys live in that file. With the file and its passphrase you can rebuild the wallet on any supported computer.

### How often should I back up?
After the first receive, after you create a new address, and before every update or resync.

### Can I back up while the wallet runs?
File, then Backup Wallet works while running. For a manual file copy, close the wallet first.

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
- [Netko Wallet restore steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md)
- [Netko Wallet encryption guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md)
- [Netko wallet.dat migration guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
