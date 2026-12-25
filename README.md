# PipraPay for MyBill

Self-hosted payment automation for bKash, Nagad, Rocket, Upay and more through your own PipraPay panel. Every payment is verified with your panel before the invoice is marked paid.

This is the official PipraPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- PipraPay website: https://piprapay.com
- PipraPay API documentation: https://piprapay.readme.io/reference/overview

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **PipraPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the PipraPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Panel URL | text | Yes |
| API Key | password | Yes |
| Charge currency | select | No |

- **Panel URL** — Your PipraPay installation, for example https://pay.example.com. Add this site's domain under Domains in PipraPay so the return and webhook URLs are accepted.
- **API Key** — From Brand Settings > API in PipraPay. It needs the Create Payment and Verify Payment permissions.
- **Charge currency** — Must be enabled for your brand in PipraPay. Invoices in other currencies are converted using your exchange rates.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-piprapay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
