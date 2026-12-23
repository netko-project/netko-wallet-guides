![Netko Wallet no block source fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet No Block Source Available: Meaning and Fix

Understand the message, connect peers, and restart the sync.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To refresh the client, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

"No block source available" means the wallet has no usable peer to download blocks from. It appears when the peer list is empty, the connection is blocked, or the local peer records are stale. Restore peers on port 25960, clear peers.dat, and restart the node from the latest build.

<!-- ARTICLE-BODY-BEGIN -->

## What the Message Tells You About the Node
The wallet knows the chain exists but cannot find a peer that serves blocks. Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, because older builds can carry retired seed nodes. Then check that the computer reaches the internet and that outbound TCP port 25960 is open. The status bar often shows zero connections at the same time.

## Rebuilding the Peer List
Close the wallet, open the data directory, and delete peers.dat only. Reopen the wallet and watch the connection count. If the count stays at zero, follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet peer connection fix</a> for firewall, clock and addnode checks. Never touch wallet.dat while you diagnose the network.

## Restarting the Sync from a Clean State
If peers connect but the message remains, stop the wallet and copy wallet.dat to a safe drive. Remove the blocks and chainstate folders, keep wallet.dat and netko.conf, then relaunch the wallet. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync recovery guide</a> lists each step in order.

For a faster first load, review the trusted paths in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md">Netko Wallet bootstrap options</a> before you import any file.

## Verifying Recovery
Watch the block height rise and confirm peers stay connected for several minutes. Keep the wallet open until progress reaches the current tip, then check your balance and transaction list. If the error returns, change networks once and repeat the peer reset.

## FAQ

### Does the message mean my coins are lost?
No. It only says the node cannot find peers right now. Your keys stay in wallet.dat.

### Can I use addnode to pick a peer?
Yes. Add a reachable peer with an addnode= line in netko.conf, then restart the wallet.

### Should I download a bootstrap file?
Only from a trusted source you can verify. The safe default is a clean sync from the current release.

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
- [Netko Wallet peer connection fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md)
- [Netko Wallet sync recovery guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko Wallet bootstrap options](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
