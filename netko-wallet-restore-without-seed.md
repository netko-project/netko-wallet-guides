![Netko Wallet recovery without a seed phrase guide](assets/netko-wallet-guide-article-banner.png)

# Recovering Netko Wallet Without a Seed Phrase

Netko Wallet uses wallet.dat, not a seed phrase. Here is the path back.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To rebuild the wallet, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet never shows a recovery phrase. Your keys live in wallet.dat, so recovery means restoring that file from a backup and unlocking it with its passphrase. If you have the file, you have the keys. If the file is lost and no copy exists, the keys cannot be rebuilt from the chain.

<!-- ARTICLE-BODY-BEGIN -->

## Why Netko Wallet Has No Seed Phrase
The desktop wallet follows the core wallet model: keys are generated into wallet.dat in your data directory. The interface offers Backup Wallet instead of a word list. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> before you restore, so the new wallet reads old wallet.dat files without trouble.

## Finding a Usable wallet.dat File
Look on every drive, USB stick and old computer that ever ran Netko Wallet. The file is named exactly wallet.dat and sits in the Netko data folder, for example ~/.netko/ or %APPDATA%\Netko\. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/identify-netko-wallet-dat.md">Netko wallet.dat identification guide</a> shows how to tell the real file from logs, peers.dat and chain folders. Use the newest copy, and do not open the file in a text editor.

## Restoring the File and Its Passphrase
Close the wallet, put wallet.dat in the data directory, and start the wallet again. If the original wallet was encrypted, the restore asks for the passphrase you set with Encrypt Wallet. Test the restore steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> and wait for the node to sync before you judge the balance.

## When You Have the File but Forgot the Passphrase
No server, support desk or developer can reset the passphrase; the wallet file is the only copy of the key. Try the exact wording and keyboard layout you used at setup. If you still have a second backup with the same passphrase, check whether you also kept a note of it in an <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md">offline Netko Wallet passphrase record</a> before you try guesses on the only copy.

## FAQ

### Can support recover coins without wallet.dat?
No. Keys exist only in your wallet file, and nobody can regenerate them.

### I found an old wallet.dat. Can I still use it?
Yes. Put it in the data directory of the current release and let the wallet sync and rescan.

### Does the passphrase contain a hint?
No. Netko Wallet stores no passphrase reminder. Only you hold that information.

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
- [Netko wallet.dat identification guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/identify-netko-wallet-dat.md)
- [Netko Wallet passphrase record](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-password.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
