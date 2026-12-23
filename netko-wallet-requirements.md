![Netko Wallet requirements guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Requirements: OS, Disk Space and Network

What your computer needs to run the Netko desktop wallet.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


Before you start, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet runs on 64-bit Windows 10 (1909) or later, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or newer. It needs free disk space for the Netko blockchain, a stable internet connection, and outbound access on P2P port 25960. A synced full node needs more room over time as the chain grows.

<!-- ARTICLE-BODY-BEGIN -->

## Supported Operating Systems and Hardware
Pick the package for your platform from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>. Windows uses the 64-bit .exe installer, macOS uses the .dmg image, and Linux uses the x64 .zip archive. The release page lists the same minimum requirements for every platform, so choose the file that fits the machine you already own.

## Disk Space and Blockchain Size
The wallet stores blocks, chainstate and wallet.dat in its data directory. The chain grows with every block, so plan for a folder that expands over the months. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md">Netko Wallet sync time guide</a> explains how disk speed and peer count affect the first sync. Keep at least ten percent of the drive free so the database can grow without trouble.

## Network Ports and Connection Needs
Netko Wallet uses TCP port 25960 for peer-to-peer traffic and port 25970 for local RPC calls. Allow outbound traffic on 25960 in your firewall. Port 25970 is for local tools only and should never be opened to the internet. A wired connection or stable Wi-Fi helps during the first sync. If the count sits at zero, the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists the fresh release files that carry current peer seeds.

## Looking at the Linux Baseline
Linux users need an x64 distribution with the standard desktop libraries and a terminal for the install command. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-linux-install.md">Netko Wallet Linux install guide</a> covers extraction, the executable bit, and the ~/.netko/ data folder. The wallet archive is a .zip file, so keep the unzip tool available on the machine.

## FAQ

### How much room does the Netko Wallet chain take?
It grows with the chain. Reserve several gigabytes and keep about ten percent of the drive free for the database.

### Does Netko Wallet run on 32-bit Windows?
The release targets 64-bit Windows 10 (1909) or later. Install the 64-bit build.

### Which port must I open?
Allow outbound TCP 25960 for peers. Leave RPC port 25970 closed to the internet.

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
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet sync time guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md)
- [Netko Wallet Linux install guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-linux-install.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
