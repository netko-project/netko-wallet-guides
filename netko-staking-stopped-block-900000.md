![Netko staking after block 900000 guide](assets/netko-wallet-guide-article-banner.png)

# Netko Staking Stopped at Block 900000: What Changed

The reward fell from 25 to 0.25 NETKO. Update to keep staking correct.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the corrected reward calculation, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Block 900,000 changed the Netko proof-of-stake reward from 25 NETKO to 0.25 NETKO per block plus fees. Rewards became smaller and less frequent. The current release also corrects the staking subsidy math for this era, so wallets on older builds show wrong or zero rewards. Update and keep your coins staking.

<!-- ARTICLE-BODY-BEGIN -->

## What Block 900,000 Changed for Stakers
Netko paid 25 NETKO per proof-of-stake block until block 900,000. From that height the subsidy dropped to 0.25 NETKO per block, plus transaction fees, so the same wallet weight earns less per block. Install the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so your wallet calculates the smaller subsidy correctly when it finds a block.

## Why Old Builds Looked Stuck
Older builds used stale subsidy assumptions and could reject or misreport rewards in the new era. The current release includes the fix for post-900,000 staking subsidy math, so block rewards show the right value. For getting back to staking, use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking setup guide</a>. Keep the wallet unlocked for staking only and synced to the tip.

## Recognising Normal Behaviour After the Change
A smaller reward with longer gaps is expected, because 0.25 NETKO is one hundredth of the old subsidy. Your chance per block still grows with the mature coin amount in the wallet. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md">Netko Wallet staking fix</a> covers the checks for sync, unlock state and maturity if no rewards arrive at all.

## Updating Safely Through the Reward Change
If you have not opened the wallet since before block 900,000, back up wallet.dat first, then install the release and let the node sync. The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md">Netko Wallet update guide</a> explains the upgrade order and how to confirm the new version after launch. Your keys and address stay the same through the update.

## FAQ

### Is staking broken after block 900,000?
No. The reward is simply 0.25 NETKO per block plus fees. The current release handles it correctly.

### Will older builds ever stake again correctly?
Update to the current release. Older builds carry the wrong subsidy math and the encryption freeze.

### Did the change reduce my balance?
No. Only the block reward changed. Existing coins stay in wallet.dat.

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
- [Netko Wallet staking setup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md)
- [Netko Wallet update guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md)
- [Netko Wallet staking fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
