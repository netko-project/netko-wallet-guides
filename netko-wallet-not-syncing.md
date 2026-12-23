![Netko Wallet not syncing fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Not Syncing: Fix Stalled Blockchain Sync

Restore peer discovery, clear stale data, and finish the sync.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For sync work, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A synced node is required for balances, deposits and staking to show correctly. When Netko Wallet stops syncing, the usual causes are an outdated build, zero peers on port 25960, stale peer records, or chain data that needs a clean resync. Back up wallet.dat first, then work through the fixes below in order.

<!-- ARTICLE-BODY-BEGIN -->

## First Steps When Netko Wallet Stops Syncing
Back up wallet.dat, close the wallet, and install the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> before you change any setting. Old builds carry outdated seed lists and can stall on newer blocks. Confirm that your system clock uses automatic time and that port 25960 is open outbound. Then check the status bar to see whether the wallet reports zero peers, a fixed block height, or the "no block source available" message.

## Fixing Zero Peers and Stalled Headers
If the connection count is zero, check the firewall, restart the router, and confirm that the machine can reach the internet. Close the wallet and delete peers.dat only; never delete wallet.dat. Reopen the wallet so it builds a fresh peer list. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet 0 active connections guide</a> covers port rules, DNS seeds and clock drift in detail.

For a sync that freezes at one height, follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-stuck-at-same-block.md">Netko Wallet stuck block fix</a> instead of deleting data by hand.

## Clearing Chain Data Without Touching Your Keys
When a resync is required, stop the wallet and copy wallet.dat to a safe drive. Remove the blocks and chainstate folders from the data directory and leave wallet.dat and netko.conf in place. Start the wallet again and let it download the chain from peers. If you accept a faster path, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md">Netko Wallet bootstrap guide</a> first and check every file you import.

## Testing the Node After the Fix
Open Help, then Debug log, and confirm that the block height rises and peers stay connected. The wallet is healthy when the progress indicator reaches the current tip, the balance matches your records, and the status shows active connections. If the height still does not move, repeat the port check and make sure no other Netko process is running.

## FAQ

### Can I use the wallet while it syncs?
You can open the wallet, but balances and history stay incomplete until sync reaches the current block height.

### What does "frozen" mean in my wallet?
A stalled or frozen window can come from a blocked sync or a busy disk. Restart the wallet and check the sync status first.

### Will a resync delete my coins?
No. Coins live on chain, and your keys live in wallet.dat. Keep a backup of wallet.dat before any resync.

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
- [Netko Wallet 0 active connections guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md)
- [Netko Wallet stuck block fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-stuck-at-same-block.md)
- [Netko Wallet bootstrap guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
