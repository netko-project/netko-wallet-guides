![Netko Wallet setup guide](assets/netko-wallet-guide-article-banner.png)

# How to Set Up Netko Wallet and Create a Wallet

Create a local Netko wallet, protect it, and read your first address.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


Before the first start, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Setting up Netko Wallet takes a few minutes: install the desktop client, open it once to create the data directory, encrypt the new wallet with a strong passphrase, and back up wallet.dat. The wallet then syncs the Netko blockchain as a full node. You hold the keys on your own computer from the first minute.

<!-- ARTICLE-BODY-BEGIN -->

## Installing the Client Before First Setup
Begin with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> for your operating system. The Windows installer, macOS disk image and Linux archive all contain the same desktop wallet with a local wallet.dat file. Close any older Netko process before you launch the new build so the data directory is free.

## Creating and Encrypting Your Netko Wallet
After the first launch, the wallet creates a fresh wallet.dat. Move to Settings and choose Encrypt Wallet, then enter a long passphrase that you store offline. The passphrase protects the keys on disk; no server holds a copy. If you already have an older backup, use the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup guide</a> to keep a safe copy of the new file before you fund it.

## Getting Your Address and Making a First Backup
Open the Receive tab to see your Netko address. Copy it and check the first and last characters before you share it. Before any deposit arrives, create an updated offline copy of wallet.dat with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download and install steps</a> handy for the current build, and store the file on two separate drives away from the computer.

## Turning on Staking After the Wallet Syncs
Wait until the node reaches the current chain tip, then unlock the wallet for staking only and leave the application open. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> explains the unlock option, coin maturity, and what happens after a deposit. Staking needs a synced node, so let sync finish before you change any staking settings.

## FAQ

### How long does setup take?
Installation and wallet creation take a few minutes. The full-node sync that follows is the long part.

### Can I skip wallet encryption?
You can run the wallet unencrypted, but encryption protects your keys if someone copies wallet.dat. Set a passphrase before you deposit NETKO.

### Does setup create a seed phrase?
Netko Wallet is a core-style desktop wallet. Your keys live in wallet.dat, so the wallet.dat backup is the item you must protect.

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
- [Netko Wallet download and install](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet backup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Netko Wallet staking guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
