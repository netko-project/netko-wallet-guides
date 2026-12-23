![Netko Wallet download guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Download for Windows, macOS and Linux

Get the official Netko desktop client for your operating system.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the current build, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet is a self-custodial desktop wallet for Netko (NETKO). Choose the package that matches your operating system: an .exe installer for Windows, a .dmg disk image for macOS, or a .zip archive for Linux. Every package stores your private keys locally in wallet.dat and runs a full node on the Netko network.

<!-- ARTICLE-BODY-BEGIN -->

## Choosing the Correct Netko Wallet Package for Your Computer
Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and select the file that matches your machine. Windows users take netko-wallet-v1.0.0.4-win.exe, macOS users take netko-wallet-v1.0.0.4-macos.dmg, and Linux users take netko-wallet-v1.0.0.4-linux.zip. The release page lists one SHA-256 value per file so you can confirm the download.

## Installing the Desktop Client and Checking the Hash
Download the file, then verify the SHA-256 value with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a> before you run anything. The install steps are short:
1. Save the file from the release page to a folder you control.
2. Compare its SHA-256 hash with the value on the release page.
3. Run the installer on Windows, open the disk image and drag the app to Applications on macOS, or extract the archive on Linux.
4. Launch Netko Wallet and let the node start syncing.

## Completing First-Run Setup After the Download
The first launch creates your local data directory and a fresh wallet.dat file. Move straight to the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> to create or restore a wallet, set a passphrase, and read your receiving address. Write down your passphrase and keep it offline before you send any NETKO to the wallet.

## Checking System Needs Before You Upgrade
Check the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md">Netko Wallet system requirements</a> before you replace an older installation. The wallet needs free disk space for the Netko blockchain, a stable internet connection for the full node, and outbound access on P2P port 25960. Keep your existing wallet.dat when you upgrade; the installer replaces the application, not your keys.

## FAQ

### Where can I download Netko Wallet?
Get every file from the official release link in this guide. The release page holds the Windows, macOS and Linux packages plus their SHA-256 values.

### Is the Linux download an installer?
No. The Linux package is a .zip archive. Extract it, make the Netko desktop binary executable, then launch it from the extracted folder.

### Do I need to remove my old wallet first?
No. Back up wallet.dat, then install the new release over the old application and keep your data directory in place.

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
- [Netko Wallet setup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md)
- [Netko Wallet checksum verification](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Netko Wallet system requirements](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
