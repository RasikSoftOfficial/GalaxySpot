# GalaxySpot 1.0.0 Beta for Windows x64

Capture a region, add arrows and notes, then copy the image or save it as PNG, JPEG or BMP. Search local History for recognized text and reopen pencil-marked entries to edit individual annotations.

**Unsigned test build.** Windows may warn or block installation. Keep Windows protections enabled. If blocked, stop and wait for a trusted release. The checksum checks file integrity only. It does not verify the publisher or establish safety.

## Before installing
- Use a disposable test PC with Windows 10 build 19041 or newer, or Windows 11, x64. Avoid machines with an existing GalaxySpot installation.
- Read the [beta license](LICENSE.md), [privacy policy](PRIVACY.md) and [runtime notices](NOTICES.txt).
- Use fictional examples. History stores images, editable layers and recognized text locally without app-level encryption. Enable private mode before capturing to skip new entries. Do not rely on automatic redaction.
- Windows OCR requires a supported language. No upload server is provided.

## Verify the download
Download GalaxySpot-1.0.0-Setup-x64.msi under Releases. Open PowerShell in the download folder and run:

    Get-FileHash -Algorithm SHA256 .\GalaxySpot-1.0.0-Setup-x64.msi

Expected SHA-256:

    6c9c401af4af8fd2ad51778f96e240990b4bb9a425769040cfcff44b920e70be

Stop if the value differs. Scan the file with your security software before installing.

## Test and remove
Launch from Start. Click the tray feather, drag to select a region and draw an arrow. Save, open History and double-click the pencil entry. Try moving the arrow. Right-click the feather for Options and Exit. To remove, exit and use Windows Settings > Apps > GalaxySpot > Uninstall. Saved files, settings and local history may remain.

Report problems to RasikSoft.official@gmail.com with the Windows version and steps to reproduce. Do not include confidential screenshots, credentials or personal documents.
