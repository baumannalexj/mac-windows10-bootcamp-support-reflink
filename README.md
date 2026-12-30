# mac-windows10-bootcamp-support-reflink

Where to download Apple's Boot Camp Windows support software (drivers) for running
Windows 10 on a **MacBook Pro 16-inch, 2019 (`MacBookPro16,1`)**.

This repo only has links. It does not contain any drivers; everything downloads from Apple.

| | |
|---|---|
| Boot Camp version | 6.1.7748 |
| Apple product ID | `061-62383` |
| Package build date | 2019-12-09 |
| Posted in Apple's catalog | 2020-01-08 |

## Download

**[BootCampESD.pkg (701 MB, from Apple)](http://swcdn.apple.com/content/downloads/57/59/061-62383/5cwdopr0f0k6f3lqzb6j3ecnjx2ok9fdiw/BootCampESD.pkg)**

Apple has no normal download page for this package. Boot Camp Assistant looks it up in
Apple's software update catalog and downloads it from the same address.

- [Manifest, which lists the supported model](https://swdist.apple.com/content/downloads/57/59/061-62383/5cwdopr0f0k6f3lqzb6j3ecnjx2ok9fdiw/061-62383.English.dist)
- [Catalog of all packages](https://swscan.apple.com/content/catalogs/others/index-10.15-10.14-10.13-10.12-10.11-10.10-10.9-mountainlion-lion-snowleopard-leopard.merged-1.sucatalog)
- [Apple's instructions](https://support.apple.com/en-us/102465)

### Verify the download

SHA-256 of `BootCampESD.pkg`, as downloaded on 2026-12-30:

```
d5ff6048b7113ea4335c2623549c6d45ed12fad92fb3ec44df9712b3a5f5ed7b
```

In PowerShell: `Get-FileHash BootCampESD.pkg`

The `Digest` in Apple's catalog (`fb8404c2301cf28ab9c4f3122792560e069b7aea`) is the SHA-1 of
the package's table of contents, so it will not match a SHA-1 of the whole file.

## Extract and install

1. On Windows, use [7-Zip](https://www.7-zip.org) to extract, in order:
   `BootCampESD.pkg` > `Payload~` > `Library/Application Support/BootCamp/WindowsSupport.dmg`.
   This gives two folders, `BootCamp` and `$WinPEDriver$`.
2. Then either:
   - **Windows already installed:** run `BootCamp\Setup.exe`.
   - **Installing Windows:** copy both folders to the root of the USB installer. Windows
     Setup loads the drivers in `$WinPEDriver$` automatically.

## Other Mac models

These drivers are specific to `MacBookPro16,1`. To get the right package for another Mac:

- **On macOS:** Boot Camp Assistant > Action menu > Download Windows Support Software.
- **On Windows:** [brigadier](https://github.com/timsutton/brigadier) finds and downloads
  the package for a given model, for example `brigadier --model MacBookPro16,1`.

Not affiliated with Apple. Boot Camp and its drivers belong to Apple Inc. and its suppliers.
