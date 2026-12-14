<div align="center">
  <a href="https://www.suntekai.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png">
      <img alt="SUNTEK Technology Co., Ltd." src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/logo-light.png" height="44">
    </picture>
  </a>

  <h1>SUNTEK POS &amp; Kiosk Checkout Demo</h1>

  <p>
    <strong>Official Retail &amp; Self-Service Checkout Demo Releases</strong> &middot; <em>Enjoy Smarter Service</em><br>
    Signed Android APK and compiled Windows desktop demonstration releases for SUNTEK commercial terminals by <strong>SUNTEK Technology Co., Ltd.</strong>
  </p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Commercial_Demo-172A88?style=for-the-badge" alt="License"></a>
    <a href="https://github.com/SUNTEK-Official/suntek-demo-pos-checkout/releases"><img src="https://img.shields.io/github/v/release/SUNTEK-Official/suntek-demo-pos-checkout?style=for-the-badge&color=F39800&label=Release" alt="Releases"></a>
    <img src="https://img.shields.io/badge/Platforms-Android_%26_Windows-2563EB?style=for-the-badge" alt="Platforms">
    <a href="mailto:support@suntekai.com"><img src="https://img.shields.io/badge/Support-support%40suntekai.com-0B1437?style=for-the-badge" alt="Support"></a>
  </p>

  <p>
    <a href="#supported-hardware-showcase">Hardware Targets</a> &nbsp;&bull;&nbsp;
    <a href="#key-demo-capabilities">Features</a> &nbsp;&bull;&nbsp;
    <a href="#official-downloads--sha-256-verification">Downloads</a> &nbsp;&bull;&nbsp;
    <a href="#installation-guide">Installation</a> &nbsp;&bull;&nbsp;
    <a href="#support">Support</a>
  </p>

  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-product-family.webp" alt="SUNTEK Checkout Hardware Ecosystem" width="100%">
</div>

> [!NOTE]
> Application source code is the proprietary intellectual property of **SUNTEK Technology Co., Ltd.** This public repository hosts installation documentation and SHA-256 verified binary packages distributed exclusively via [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-demo-pos-checkout/releases).

---

## Supported Hardware Showcase

<table>
  <tr>
    <td align="center" width="25%">
      <a href="https://github.com/SUNTEK-Official/suntek-sdk-sm6"><img src="./assets/prod-sm6.webp" alt="SM6 Handheld POS" height="120"></a><br>
      <strong>SM6 Smart POS</strong><br>
      <sub>Built-in Thermal Printer &amp; Customer Display</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/SUNTEK-Official/suntek-sdk-sc1-sk1"><img src="./assets/prod-sc1.png" alt="SC1 Desktop POS" height="120"></a><br>
      <strong>SC1 Desktop POS</strong><br>
      <sub>USB Host ESC/POS Printing</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/SUNTEK-Official/suntek-sdk-sk7"><img src="./assets/prod-sk7.webp" alt="SK7 Kiosk" height="120"></a><br>
      <strong>SK7 Kiosk</strong><br>
      <sub>Self-Service Ordering &amp; Receipt Printing</sub>
    </td>
    <td align="center" width="25%">
      <a href="https://github.com/SUNTEK-Official/suntek-sdk-printer-scp80"><img src="./assets/prod-scp80.webp" alt="SCP80 Printer" height="120"></a><br>
      <strong>SCP80 Printer</strong><br>
      <sub>Windows ESC/POS, TSPL &amp; CPCL Demo</sub>
    </td>
  </tr>
</table>

---

## Key Demo Capabilities

```mermaid
flowchart LR
    UI["Checkout Demo UI"] --> Print["Thermal Receipt & QR Printing"]
    UI --> SubLCD["Customer Sub-Display (SPI / Secondary Screen)"]
    UI --> Cart["Product Catalog, Cart & Payment Flow"]
    Print --> Builtin["Built-in POS Printer"]
    Print --> USB["External USB ESC/POS Printer"]
```

- **Full Retail Checkout Workflow**: Demonstrates catalog browsing, cart management, hold/clear actions, payment confirmation dialogs, and localized item presentation.
- **Built-In & USB Thermal Receipt Printing**: Supports integrated terminal printers as well as external USB ESC/POS receipt printers with QR code generation.
- **Secondary Customer Sub-Display**: Updates customer-facing totals, item summaries, and payment QR codes in real time on supported dual-screen POS terminals.
- **Windows Desktop Evaluation Package**: Includes a compiled Windows checkout utility showcasing `ESC/POS`, `TSPL`, and `CPCL` printing workflows with `SCP80` and compatible printers.

---

## Official Downloads & SHA-256 Verification

Download official signed Android `.apk` and Windows `.zip` packages from [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-demo-pos-checkout/releases), and verify package integrity against `SHA256SUMS.txt` before deployment:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows PowerShell
Get-FileHash .\suntek-pos-checkout-demo-*.apk -Algorithm SHA256
```

---

## Installation Guide

### Android Terminals (`SM6`, `SC1`, `SK7`)

1. Download the signed release `.apk` from [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-demo-pos-checkout/releases).
2. Install onto a SUNTEK Android terminal via USB/LAN ADB or deploy through **SUNTEK MDM Cloud**:
   ```bash
   adb install -r suntek-pos-checkout-demo-*.apk
   ```
3. Launch **Checkout Demo** on the terminal and grant USB host permission if connecting an external receipt printer.

### Windows Desktop (`SCP80`)

1. Download and extract the Windows `.zip` package from [**GitHub Releases**](https://github.com/SUNTEK-Official/suntek-demo-pos-checkout/releases) into a local folder.
2. Connect your SUNTEK thermal printer over USB or serial interface and run the included demonstration executable.

---

## Documentation & Licensing

- **License**: [`LICENSE`](./LICENSE) (SUNTEK Commercial Software Demo License)
- **Third-Party Notices**: [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)
- **Changelog**: [`CHANGELOG.md`](./CHANGELOG.md)
- **SDK Integration Portals**: For building custom applications on SUNTEK hardware, visit [`suntek-docs`](https://github.com/SUNTEK-Official/suntek-docs).

---

## Support

- **Technical Support**: [support@suntekai.com](mailto:support@suntekai.com)
- **Security Disclosures**: See [`SECURITY.md`](https://github.com/SUNTEK-Official/.github/blob/main/SECURITY.md) or email [support@suntekai.com](mailto:support@suntekai.com)
- **Official Website**: [https://www.suntekai.com](https://www.suntekai.com)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/SUNTEK-Official/.github/main/profile/assets/banner-about-factory.webp" alt="SUNTEK Smart Manufacturing Facility" width="100%">
  <br><br>
  <strong>SUNTEK Technology Co., Ltd.</strong> &mdash; <em>Smart Commercial Terminal Hardware Manufacturer Since 2010</em><br>
  <sub>80+ Export Countries &middot; 5,000,000+ Terminals Shipped &middot; ISO 9001 / ISO 27001 / CE / RoHS</sub><br>
  <sub><a href="https://www.suntekai.com">www.suntekai.com</a> &middot; Copyright &copy; 2026 SUNTEK Technology Co., Ltd. All rights reserved.</sub>
</div>
