![Netko Wallet encryption freeze fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Freezes When Encrypting: Fixed in the Current Release

Why the window locks up and how to finish encryption.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To get the fix, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

An older Netko Wallet build could stop responding while it encrypted or decrypted wallet.dat. The current release includes the fix for that freeze. Back up wallet.dat, install the current build, then run Settings, Encrypt Wallet again. Wait for the confirmation and the automatic restart before you unlock the wallet.

<!-- ARTICLE-BODY-BEGIN -->

## Checking Which Build You Run
Open Help, then About, and read the version number. If you run an older build, start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and install it over the old program files with wallet.dat kept in place. This release includes the freeze fix for encryption and decryption, so the passphrase step completes without the window locking up.

## Backing Up Before You Encrypt
Close the wallet and copy wallet.dat to an offline drive before you add a passphrase. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> lists the data folder for each system. Keep the backup until you confirm the new passphrase unlocks the wallet, and store the passphrase separately from every copy.

## Running Encrypt Wallet Step by Step
Open Settings, choose Encrypt Wallet, type the passphrase twice, and confirm. The wallet re-encrypts the keys, restarts, and then asks for the passphrase to unlock. The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md">Netko Wallet encryption guide</a> covers passphrase strength and the staking-only unlock option. Do not close the window while the restart runs.

## When the Old Build Still Locks Up
If a machine cannot upgrade right away, wait several minutes before you force the process to close; interrupting encryption can leave wallet.dat half written. Replace the file from your backup and complete the update with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md">Netko Wallet update steps</a>, then encrypt again on the fixed release.

## FAQ

### Did the passphrase change during the freeze?
No. If encryption stopped halfway, the passphrase may be unclear. Restore the backup and repeat on the current release.

### Is it safe to force quit the wallet?
Only as a last resort. A backup of wallet.dat protects you if a quit interrupts the write.

### Why did my wallet stop responding at 100 percent?
Old builds blocked the window during the final write. The current release finishes the step and restarts the wallet.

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
- [Netko Wallet encryption guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-encrypt.md)
- [Netko Wallet update steps](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
