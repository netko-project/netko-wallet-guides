![Netko Wallet not staking fix](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Not Staking: Why Rewards Stop and How to Restart

Check the build, sync, unlock state, and coin maturity.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the staking fix, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

When Netko Wallet stops staking, check four things in order: the build is current, the node is fully synced, the wallet is unlocked for staking only, and the coins are mature. If all four are fine, expect rewards to arrive by chance, not on a fixed schedule. Older builds also mishandled the reward math after block 900,000.

<!-- ARTICLE-BODY-BEGIN -->

## Updating to the Build That Handles Staking Correctly
Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, which includes fixes for the encryption freeze and for staking subsidy math after block 900,000. Install it over the old application and keep wallet.dat in place. Open Help, then About, to confirm the new version before you judge staking again.

## Checking Sync, Unlock State and Maturity
Your node must sit at the current block height with active peers. Unlock the wallet for staking only in Settings, and confirm the coins you expect to stake have enough confirmations. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> walks through the unlock option and what staking pays in each reward era.

If the node never reaches the tip, fix sync first with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync fixes</a>.

## Understanding the Smaller Reward After Block 900,000
Staking rewards fell from 25 NETKO to 0.25 NETKO per block plus fees at block 900,000, so rewards appear less often and are much smaller. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md">Netko staking change explainer</a> shows how the current release calculates the new subsidy and why old builds could look stopped. A lower frequency is normal, not a fault.

## Reading the Staking Indicator
Open the wallet and look at the staking icon in the status bar. An unlocked, synced wallet with mature coins shows active staking. If the icon stays off, lock and unlock for staking only again, then restart the wallet and let peers reconnect.

## FAQ

### Why did staking stop right after an update?
Confirm the update finished and the wallet is unlocked for staking only again. Updates lock the wallet by design.

### How often should I expect a stake?
By chance, based on your weight and the network total. Intervals vary widely for small balances.

### Do coins need to be mature to stake?
Yes. Newly received coins wait for network confirmations before they join the staking weight.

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
- [Netko Wallet staking guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md)
- [Netko staking change explainer](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md)
- [Netko Wallet sync fixes](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
