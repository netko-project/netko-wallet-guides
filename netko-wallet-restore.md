![Netko Wallet restore guide](assets/netko-wallet-guide-article-banner.png)

# How to Restore Netko Wallet from a wallet.dat Backup

Put your backup back in place, sync, and read your balance.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


Before you restore, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

To restore Netko Wallet, close the app, copy your backed-up wallet.dat into the Netko data directory, and start the wallet again. The node syncs the chain and rescans the file for your keys. Your balance returns once the chain reaches the current tip, and the passphrase is the one from the backup.

<!-- ARTICLE-BODY-BEGIN -->

## Preparing to Restore Your Keys
Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> on the computer that will hold the wallet. Open the wallet once so it creates the data directory, then close it. Find your newest backup and confirm the file name is exactly wallet.dat. Keep the backup on its external drive until the restore works.

## Placing wallet.dat in the Data Directory
Copy the backup into the Netko data directory and replace the existing wallet.dat if one is there. On Windows the folder is %APPDATA%\Netko\, on macOS it is ~/Library/Application Support/Netko/, and on Linux it is ~/.netko/. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/identify-netko-wallet-dat.md">Netko wallet.dat identification guide</a> shows how to spot the right file. Start the wallet and unlock it with the passphrase that protected the backup.

## Syncing and Rescanning After the Restore
The wallet loads the keys and rebuilds its transaction history from the chain. If balances look empty, confirm the node reached the current tip and let the rescan finish. A clean resync helps when history stays incomplete; follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup steps</a> to keep a fresh copy after the restore succeeds.

## When the Backup Has No Passphrase or No Seed
Netko Wallet has no seed phrase; the wallet.dat file is the recovery. If you encrypted the original wallet, the backup needs that same passphrase. Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore-without-seed.md">Netko Wallet recovery without a seed guide</a> when you are not sure which file or passphrase you have.

## FAQ

### Can I restore on a different computer?
Yes. Install the current release, put wallet.dat in the data directory, and let the node sync.

### Do I need the old data folder?
No. wallet.dat holds the keys. The blocks folder is rebuilt during sync.

### Why does the restored wallet show zero balance?
The node has not finished syncing or rescanning. Wait for the current block height first.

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
- [Netko Wallet backup steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Netko Wallet recovery without a seed guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore-without-seed.md)
- [Netko wallet.dat identification guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/identify-netko-wallet-dat.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
