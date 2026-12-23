![Netko Wallet stuck block fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Stuck at the Same Block: Recovery Steps

Clear stale peers, verify the chain, and resume sync safely.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For a clean restart, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

When Netko Wallet freezes at one block height, the node has stopped receiving or accepting new blocks. Typical causes are stale peer data, a clock problem, or chain data left on an old fork. Back up wallet.dat first, update the client, then refresh peers and resync if needed.

<!-- ARTICLE-BODY-BEGIN -->

## Confirming the Block Height Really Stopped
Leave the wallet open for five minutes and watch the height and peer count. If the height does not move and peers are connected, note the current value. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so the node runs the latest consensus code before you change any data.

## Refreshing Peers and Restarting the Node
Close Netko Wallet, open the data directory, and delete peers.dat only. Check that automatic time is on and that port 25960 is open outbound. Reopen the wallet and wait for peers to reconnect. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet not syncing guide</a> covers the full order of checks if the height stays frozen.

## Checking for a Chain Split
A stopped node can be on a stale branch after an update or a long offline period. Compare your height with another synced wallet or explorer before you resync. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md">Netko Wallet chain height guide</a> explains how to compare heights and hashes safely.

Copy wallet.dat to an offline drive with the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> before you touch chain data.

## Resyncing Without Losing Your Keys
Stop the wallet, keep wallet.dat and netko.conf, and remove the blocks and chainstate folders from the data directory. Start the wallet and let it download the chain again. Your balance returns after the node reaches the current tip and rescans the keys in wallet.dat.

## FAQ

### What if the block number changes but progress stays at 99 percent?
Progress can pause near the tip while the node verifies recent blocks. Give it time and check the peer count.

### Can a power cut cause this?
Yes. A sudden shutdown can leave chain data inconsistent. A safe resync fixes the local copy.

### Will resyncing change my address?
No. Your address and keys come from wallet.dat and stay the same.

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
- [Netko Wallet not syncing guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko Wallet chain height guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md)
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
