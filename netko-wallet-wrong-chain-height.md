![Netko Wallet chain height fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Wrong Chain Height: Compare Peers and Resync

Check height, compare hashes, and return to the main chain.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For current chain rules, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A different chain height usually means the node is on a stale branch, has not finished syncing, or runs an outdated build that rejects new blocks. Compare your height with another synced wallet, check your client version, then resync from a clean state if the values do not match.

<!-- ARTICLE-BODY-BEGIN -->

## Comparing Heights Across Two Nodes
Open Netko Wallet and note the block height in the status area. Compare that value with a second synced wallet or a public Netko explorer. A healthy synced node stays within a block or two of the network tip. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so your node follows the current consensus rules.

## When One Node Is Behind the Network
If your height trails the network, the node is still syncing or lost peers. Check the peer count and allow sync to continue. Finish the steps in the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync guide</a> if the height stops moving. A large gap after a long offline period is normal and closes on its own.

## When Your Node Is on a Different Branch
A node that reports a higher or different chain at the same peer count can sit on a stale branch after a fork scare or a half finished update. Close the wallet, copy wallet.dat to an offline drive, and resync the chain data. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup steps</a> show how to save wallet.dat before you remove blocks and chainstate.

After the resync, check that the balance matches your records with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-coins-disappeared-after-resync.md">Netko Wallet resync balance guide</a>.

## Recovering the Visible Balance
After a clean resync the wallet rescans wallet.dat for your keys and rebuilds transaction history. Give the rescan time to finish before you judge the balance. If history looks shorter, confirm the node reached the current tip first.

## FAQ

### Did Netko fork?
Netko is a live chain with normal block production. A height gap usually reflects a local sync state, not a broken network.

### Can I force the wallet to switch branches?
Update to the current release and resync chain data with wallet.dat in place. Do not edit chain files by hand.

### Will a resync recover missing coins?
Resync restores the view of valid chain history for the keys in your wallet.dat. It cannot bring back coins that never existed on the main chain.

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
- [Netko Wallet sync guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko Wallet resync balance guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-coins-disappeared-after-resync.md)
- [Netko Wallet backup steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
