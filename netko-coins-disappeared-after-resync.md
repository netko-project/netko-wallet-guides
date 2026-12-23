![Netko coins disappeared after resync guide](assets/netko-wallet-guide-article-banner.png)

# Netko Coins Disappeared After a Resync: Recover the Balance

Check the chain tip, confirm wallet.dat, and wait for the rescan.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To resync on a clean start, <a href="https://github.com/netko-project/netko-wallet/releases/latest">install the current Netko Wallet release</a>.

A resync clears local chain data and rebuilds it from peers. Coins can look missing while the node is still syncing, before the rescan finds the keys, or when the node sits on the wrong branch. Confirm you loaded the right wallet.dat, let the height reach the network tip, then compare the result with an explorer.

<!-- ARTICLE-BODY-BEGIN -->

## Checking That the Wallet File Is Correct
Stop the wallet and look in the data directory. Your keys live in wallet.dat, so make sure the file in place is the one you backed up. Start clean with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>.

Confirm the folder path and the copy steps with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> for each system.

If you restored from a second file, test that copy using the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> before you touch anything else.

## Waiting for Sync and Rescan to Finish
A resynced node downloads every block before it rescans keys. Watch the block height and peer count until the height matches the current tip. Only then is the balance final. If the height differs from another wallet or explorer, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md">Netko Wallet chain height guide</a> and confirm your node follows the main chain.

## Tracing Missing Coins on the Explorer
List your receiving addresses from the Receive tab and look each one up on the public Netko explorer. The balance at an address comes from the chain, not from the local file. If the explorer shows the coins at your address, the resync has not finished yet. If the explorer shows them moved out, the keys were used from another device or the wallet was compromised.

## When the Coins Moved Without You
Check the transaction history and look for outgoing transfers you did not make. The chain height check above helps rule out a local branch problem first. If a real outgoing transaction exists, move any remaining coins to a new wallet on a clean computer and follow the safety steps before you reuse the old one.

## FAQ

### Did resyncing delete my coins?
No. Resync deletes only local chain data, not wallet.dat or the coins on the chain.

### How long does a rescan take after sync?
It depends on how many keys have been used. Wait until the node reaches the current block height.

### What if only some transactions are missing?
The rescan may still be running. Check the explorer for those addresses before you worry.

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
- [Netko Wallet chain height guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md)
- [Netko Wallet restore guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md)
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
