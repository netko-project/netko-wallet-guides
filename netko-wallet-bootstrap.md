![Netko Wallet bootstrap guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Bootstrap: Safe and Fast Sync Options

How to use a bootstrap file without risking your wallet.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To start clean, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Older forum threads describe bootstrap.dat as a shortcut that loads early blocks from a local file instead of peers. The safest route is a clean sync from the current release. If you import a bootstrap file, get it from a source you trust, verify its hash, and keep wallet.dat backed up before you start.

<!-- ARTICLE-BODY-BEGIN -->

## Understanding What a Bootstrap File Does
A bootstrap.dat file holds a copy of early blocks. The wallet reads it at launch, imports the blocks, then continues from peers. Bootstrap files do not hold keys and do not change wallet.dat. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so the import code and peer seeds are up to date before you look for a file.

## Checking a Bootstrap File Before You Use It
Hash every file you download with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a> and compare the result with the publisher's value. A file with no published hash is not safe to import. Place a verified bootstrap.dat in the Netko data directory while the wallet is closed, then start the wallet and let the import finish. Remove the file after the import to free disk space.

## Checking the Chain After an Import
The import can stop early or land on a stale branch. Compare your block height and hash against current peers with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md">Netko Wallet chain height guide</a>.

If the wallet does not reach the current tip, follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync recovery steps</a> and let the node sync from peers.

## When a Clean Sync Is the Better Choice
A clean sync verifies every block from genesis and avoids trusting an external host. It takes longer on the first run, but it needs no extra file. Reserve bootstrap files for slow links where a trusted, hash-checked copy exists. Either way, keep a backup of wallet.dat on an offline drive before you begin.

## FAQ

### Does a bootstrap file contain private keys?
No. It only holds public block data. Never accept a wallet.dat file from another person as a shortcut.

### Where do I put bootstrap.dat?
In the Netko data directory while the wallet is closed, then start the wallet.

### Does the wallet delete the file?
No. Remove bootstrap.dat yourself after the import finishes.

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
- [Netko Wallet sync recovery steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko Wallet checksum guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet chain height guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
