![Netko Wallet sync time guide](assets/netko-wallet-guide-article-banner.png)

# How Long Does Netko Wallet Sync Take?

What controls the first sync and how to finish it faster.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To get the fastest sync code, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A first sync downloads the Netko blockchain from peers and checks every block locally. The time depends on how much chain history exists, how many peers you reach, and the speed of your disk and connection. A fast SSD and several connected peers shorten the wait. A first sync can take a few hours; later starts are much quicker.

<!-- ARTICLE-BODY-BEGIN -->

## What Sets the Length of a First Sync
The node must fetch block data, then verify and index it. A fast disk helps most during verification. Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> because newer builds use current peer seeds and faster request handling. Keep the computer awake and the wallet open until the height reaches the current tip.

## Checking Disk Space and Connection Speed
Free disk space matters: the chain grows with every block, and the database needs room to write. Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md">Netko Wallet system requirements</a> for the minimum OS versions, P2P port and free space guidance. A wired connection or stable Wi-Fi reduces peer timeouts during the first download.

## Speeding Up a Slow Sync
If progress crawls, confirm peers stay connected and close other heavy programs. Restart the wallet once if the peer count is zero. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync fixes</a> cover stalled headers, clock drift and the peers.dat reset.

For a fresh install, look at the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md">Netko Wallet bootstrap guide</a> and follow only the trusted options described there.

## What to Expect After the First Sync
Later launches need only the blocks mined while the wallet was closed, so they finish in minutes or less. Keep the wallet open for staking so the node stays at the tip. On a Mac, a slow start can also come from a blocked app or a busy disk; finish the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> first to rule out an old package.

## FAQ

### Is a multi-day sync normal?
On a slow link or a busy HDD, a first sync can take longer. Check peer count and disk activity before changing anything.

### Does sync run when the wallet is closed?
No. The node syncs only while the desktop wallet is running.

### Do I need to keep my computer on?
Yes for the first sync. Sleep or shutdown pauses the download until you reopen the wallet.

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
- [Netko Wallet not syncing fixes](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko Wallet system requirements](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md)
- [Netko Wallet bootstrap guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
