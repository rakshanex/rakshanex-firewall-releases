<img src="Eagle-Shield.png" width="112" alt="Rakshanex Eagle Shield">

# Rakshanex Firewall • Beta 5

Test DNS policy offline, then run a loopback DNS relay with certificate-verified DNS over TLS. View aggregate decisions in a Hindi or English terminal. Linux also has a separate NFQUEUE gateway and live status reader.

[Beta 5 release page](https://github.com/rakshanex/rakshanex-firewall-releases/releases/tag/v0.1.0-beta.5)

### First run

**[Download Rakshanex Firewall Beta 5 for Windows, Linux and macOS](https://github.com/rakshanex/rakshanex-firewall-releases/releases/download/v0.1.0-beta.5/Rakshanex-Firewall-Beta5.zip)** · [SHA256SUMS.txt](https://github.com/rakshanex/rakshanex-firewall-releases/releases/download/v0.1.0-beta.5/SHA256SUMS.txt)

If the download does not start, open the [ZIP file page](https://github.com/rakshanex/rakshanex-firewall-releases/blob/0ef871898f8bf0be4df7e84eb16aa2a6d987d124/Rakshanex-Firewall-Beta5.zip) and choose **Download raw file**. Use the named ZIP above. GitHub’s automatic source archives contain a snapshot of this distribution repository.

```text
c87f3ce67b4264d345c5d3e6911909565215c4af42b21e589002006976c0a688  Rakshanex-Firewall-Beta5.zip
```

Compare the digest with an independently trusted copy before opening the ZIP.

- Windows PowerShell — use `Get-FileHash .\Rakshanex-Firewall-Beta5.zip -Algorithm SHA256` and compare the result.
- Linux — use `sha256sum -c SHA256SUMS.txt`.
- macOS — use `shasum -a 256 -c SHA256SUMS.txt`.

Extract the entire platform folder. Start with **START-HERE.txt**. From that folder run `./rakshanex -check` or `.\rakshanex.exe -check` on Windows. To copy the DNS tools to your user account, replace `-check` with `-install`. To run interactively, omit the option. Setup does not change system DNS or start a background service.

### Scope

Use in an authorized lab with synthetic data. The list is a demonstration, not a maintained threat feed. The launcher listens on 127.0.0.1 port 5354. Only DNS sent to the relay is filtered. Both trusted resolvers may see allowed names during failover. Direct legacy relay commands with a numeric upstream still use plaintext TCP. No native mobile app, graphical dashboard, endpoint antivirus or automatic cloud updater is included.

Linux x64 was tested natively. Other Linux targets were tested selectively under QEMU and Windows under Wine. macOS builds were cross-compiled only. No publisher signing, notarization, independent audit, availability guarantee or production certification. The Linux x64 install demonstration uses a one-time test key. Check notices for licensing.

### GitHub Packages

The [OCI package](https://github.com/orgs/rakshanex/packages/container/package/rakshanex-firewall-beta) contains the same ZIP and checksum. With ORAS installed, run this in an empty folder to download both files.

```sh
oras pull ghcr.io/rakshanex/rakshanex-firewall-beta:v0.1.0-beta.5
```

Verify the ZIP before extraction. This package is a file distribution, not a runnable container.
