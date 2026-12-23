![Netko Wallet 0 active connections fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet 0 Active Connections: Fix Peer Discovery

Restore peers on port 25960 and bring the node online.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For fresh default peers, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet shows 0 active connections when it cannot reach any peer on P2P port 25960. Common causes are a blocked firewall port, a stale peers.dat file, wrong system time, or an outdated build with retired seed nodes. Start with a backup of wallet.dat, then test the network path and reset the peer cache.

<!-- ARTICLE-BODY-BEGIN -->

## Checking Your Network and Firewall First
Confirm the computer has internet access, then allow outbound TCP port 25960 in Windows Firewall, macOS firewall or your Linux firewall. Corporate and campus networks sometimes block peer ports. Switch to a mobile hotspot once to test the path. Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so the client carries fresh default seed nodes and peer code.

## Resetting the Peer Cache Safely
Close Netko Wallet completely and open its data directory. Delete peers.dat only, then start the wallet again; the client rebuilds the peer list on launch. Never delete wallet.dat or the blocks folder during this step. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet not syncing guide</a> covers the full recovery order if the count stays at zero after the reset.

## Checking Clock, netko.conf and the Message That Follows
Set your system clock to automatic network time; large clock drift breaks peer handshakes. Open netko.conf and remove old addnode lines that point to dead hosts, or add a known reachable peer with addnode=. If the next message is "no block source available", move to the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-no-block-source.md">Netko Wallet no block source fix</a> and check the chain state.

## Confirming You Are on the Right Chain
When peers return, watch the block height climb. If another tool reports a different height, compare the two values with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md">Netko Wallet chain height guide</a> before you resync. A healthy node shows several peers and a rising height toward the current tip.

## FAQ

### How many peers should the wallet show?
A connected node normally shows several active connections. The exact number depends on reachable peers and your firewall.

### Is deleting peers.dat safe?
Yes. peers.dat holds only peer addresses. Leave wallet.dat untouched.

### Do I need to forward port 25960?
Outbound access is enough to sync. Port forwarding helps other nodes connect to you.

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
- [Netko Wallet no block source fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-no-block-source.md)
- [Netko Wallet chain height guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
