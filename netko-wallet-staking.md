![Netko Wallet staking guide](assets/netko-wallet-guide-article-banner.png)

# How to Stake NETKO in Netko Wallet

Unlock for staking, stay synced, and collect block rewards.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For staking on the current chain rules, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko uses proof of stake alongside proof of work. To stake, sync the wallet to the current tip, unlock it for staking only, and leave it open and online. Mature NETKO held in the wallet joins the staking weight. When your wallet finds a block, the reward arrives in a new block and the network confirms it like any other transaction.

<!-- ARTICLE-BODY-BEGIN -->

## Preparing the Wallet for Staking
Install the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> first; older builds can compute staking rewards incorrectly after block 900,000. Wait for the node to finish syncing the chain. Confirm that coins you received are mature and that the wallet shows the expected balance. Staking works on the computer where the wallet file lives; it does not need a third-party pool.

## Unlocking for Staking Only
Open Settings, then Unlock Wallet. Enter your passphrase and enable the option to unlock for staking only, so sending coins still needs the passphrase. Leave the wallet running and connected to peers. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md">Netko Wallet staking fix</a> covers the common reasons a wallet produces no reward, from locked state to zero peers.

## Understanding Netko Staking Rewards
Netko launched in 2017 with no premine and no ICO. Proof-of-work blocks paid 259 NETKO up to block 12,960, and proof-of-stake blocks paid 25 NETKO up to block 900,000. After block 900,000 the reward is 0.25 NETKO per block plus fees, which makes smaller but steady rewards. Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md">Netko staking reward change after block 900,000</a> for what changed and how the current build handles it.

## Keeping Staking Stable Over Time
Sync speed affects staking because a node that falls behind misses blocks. A stable connection and a computer that stays awake matter most. Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md">Netko Wallet sync time guide</a> to keep the first sync short and later starts quick. Refresh your wallet.dat backup after rewards arrive.

## FAQ

### Do I need to run a miner to stake?
No. Staking happens inside the synced wallet while it runs unlocked for staking only.

### Can I stake with my wallet locked?
No. Locked keys cannot sign a proof-of-stake block. Unlock for staking only while you stake.

### Do staking rewards depend on my balance?
Chance per block grows with the coin age and amount in your wallet and falls as network weight rises.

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
- [Netko Wallet staking fix](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md)
- [Netko staking reward change after block 900,000](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md)
- [Netko Wallet sync time guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
