![Netko Wallet Linux install guide](assets/netko-wallet-guide-article-banner.png)

# How to Install Netko Wallet on Linux

Extract the Linux archive, launch the Netko client, and sync.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For Linux, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet for Linux ships as netko-wallet-v1.0.0.4-linux.zip. Extract the archive, set the executable bit on the Netko desktop binary, and launch it from the extracted folder. The wallet stores its data in ~/.netko/ and runs a full node with local keys in wallet.dat.

<!-- ARTICLE-BODY-BEGIN -->

## Getting and Extracting the Linux Archive
Take the Linux package from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>. Save netko-wallet-v1.0.0.4-linux.zip, then extract it to a folder in your home directory, for example ~/netko-wallet. Open a terminal in that folder and run the install command shown below. The archive holds the desktop wallet binary netko-qt; the quick command in the install section extracts the file and starts it.

## Launching the Linux Desktop Wallet
Give the binary executable permission, then start it from the terminal or a desktop launcher. On first run the wallet writes its data directory to ~/.netko/ and creates wallet.dat. If your desktop does not show an icon, confirm you launched the binary from inside the extracted folder. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md">Netko Wallet requirements page</a> covers the x64 Linux baseline and disk space for the chain.

## Backing Up and Moving the Linux Wallet
Close the wallet before you copy ~/.netko/wallet.dat to an encrypted USB drive. If you plan to move your keys to another operating system later, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md">Netko wallet.dat Linux to Windows guide</a> first; it covers the data folder paths on both systems. Keep the original file in place until the new copy works.

## Updating the Linux Build
Download the newer Linux archive with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a>, close the running wallet, and replace the extracted program files. Leave ~/.netko/ untouched so wallet.dat and netko.conf load as before. Open outbound TCP port 25960 in your firewall so the node can reach peers and finish sync.

## FAQ

### Is there a .deb package for Netko Wallet?
This release ships the Linux client as a .zip archive. Extract it and run the binary inside.

### Where is the Linux data directory?
~/.netko/ in your home folder. It holds wallet.dat, netko.conf, blocks and chainstate.

### Why does the binary not start?
Check that the file has executable permission and that you run it from the extracted folder.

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
- [Netko wallet.dat Linux to Windows guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-dat-linux-to-windows.md)
- [Netko Wallet system requirements](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-requirements.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
