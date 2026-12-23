![Netko Wallet guides](assets/netko-wallet-download-staking-sync-safe-bootstrap-hub-banner.png)

# Netko Wallet Guides: Install, Sync, Backup and Staking Help

Step-by-step guides for the Netko Wallet desktop client on Windows, macOS and Linux.

<p align="center"><a href="https://github.com/netko-project/netko-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


> Every guide here starts with the same first step: install the current Netko Wallet release.

## What These Netko Wallet Guides Cover

This hub collects the practical tasks that desktop wallet users meet in the first week and after: installing the client on each operating system, getting the full node to sync, repairing zero connections, keeping wallet.dat safe, restoring keys on a new computer, encrypting the wallet and keeping Proof-of-Stake staking active. Each article opens with a short answer, gives the ordered fix, and links the related guide for the next step.

Netko Wallet is a self-custodial desktop client for Netko (NETKO). Private keys stay in a local wallet.dat file and the node verifies the chain itself on Windows, macOS or Linux. Commands and file names in these guides match the release page, and each fix refers to the current release so the advice stays current as builds ship. Read the article that matches your symptom, apply the first fix, then follow the next link if the problem continues.

## Installation and Setup Guides

- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> picks the right package for Windows, macOS or Linux and starts the hash check.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> creates the wallet, encrypts it and shows your first receiving address.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-windows-install.md">Netko Wallet Windows install</a> runs the .exe installer and explains the SmartScreen prompt.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-install.md">Netko Wallet macOS install</a> opens the .dmg image and moves the app to Applications.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-linux-install.md">Netko Wallet Linux install</a> extracts the .zip archive and launches the netko-qt file.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-macos-wont-open.md">Netko Wallet macOS security prompt fix</a> clears the first-launch block on macOS.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md">Netko Wallet system requirements</a> lists OS versions, disk space and the network ports.

## Sync and Connection Fixes

- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet not syncing</a> walks through the repair order when the block height stops moving.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet zero active connections</a> restores peer discovery on a fresh install.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-no-block-source.md">Netko Wallet no block source available</a> explains that message and the fix after it.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-stuck-at-same-block.md">Netko Wallet stuck at the same block</a> recovers a sync that freezes at one height.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md">How long Netko Wallet sync takes</a> sets expectations from disk speed and peer count.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-bootstrap.md">Netko Wallet bootstrap guide</a> shows how to check a bootstrap.dat file before you import it.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-wrong-chain-height.md">Netko Wallet wrong chain height</a> compares your block height and hash against current peers.

## Wallet File Backup, Restore and Migration

- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> saves wallet.dat to two offline drives and keeps the copy fresh.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> loads a wallet.dat backup on a clean install.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore-without-seed.md">Restore Netko Wallet without a seed</a> explains the wallet.dat route for a core-style wallet.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/identify-netko-wallet-dat.md">Identify a Netko wallet.dat file</a> confirms the file belongs to Netko before you use it.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md">Move Netko wallet.dat from Linux to Windows</a> copies keys between systems safely.

## Encryption and Staking Fixes

- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-freezes-when-encrypting.md">Netko Wallet encryption freeze fix</a> finishes encryption on the current release.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">How to stake NETKO</a> covers the staking-only unlock, maturity and block rewards.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md">Netko Wallet not staking</a> checks the reasons a synced, unlocked wallet earns nothing.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-staking-stopped-block-900000.md">Netko staking after block 900,000</a> explains the subsidy change to 0.25 NETKO per block.
- <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-coins-disappeared-after-resync.md">Netko coins disappeared after resync</a> lists the balance checks after a chain resync.

## Common Problems and Quick Fixes

| Symptom | First fix |
| --- | --- |
| Sync is stalled at one block | Install the current release, then follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-stuck-at-same-block.md">stuck block recovery steps</a>. |
| Wallet shows zero connections | Run through the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-0-active-connections.md">Netko Wallet connection fix</a> in order. |
| Encryption window freezes | The current release carries the fix; see the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-freezes-when-encrypting.md">encryption freeze guide</a>. |
| No staking rewards | Confirm sync and unlock state with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-staking.md">Netko Wallet staking fix</a>. |
| Keys missing on a new PC | Use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-restore.md">Netko Wallet restore guide</a> with your wallet.dat backup. |

## Questions People Ask

### Where should a new user start?
Read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> first. It selects the package for your operating system and links the setup and checksum articles.

### Does every guide need the same install?
Yes. Every fix starts from the current Netko Wallet release on the main repository. That build carries the encryption freeze fix and the corrected staking reward math.

### Can these guides recover a deleted wallet.dat?
No. No update or guide can recreate keys that no longer exist. The backup and restore articles show how to keep and reuse a copy of wallet.dat.

### Why do guides mention block 900,000?
Block 900,000 lowered the proof-of-stake subsidy from 25 NETKO to 0.25 NETKO per block plus fees. The staking articles explain what that change means for rewards.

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


## About and License

These guides are part of the netko-project account. The Netko Wallet source code is open under the MIT License in the main repository; read the LICENSE file there for the full terms. Release files, SHA-256 checksums and release notes live on the <a href="https://github.com/netko-project/netko-wallet/releases/latest">Netko Wallet release page</a>.
