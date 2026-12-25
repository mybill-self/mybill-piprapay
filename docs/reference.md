# PipraPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `piprapay`
- Class: `Modules\PaymentGateways\Piprapay\PiprapayGateway`
- Installed path: `modules/payment-gateways/piprapay/PiprapayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `panel_url` (text), required — Panel URL. Your PipraPay installation, for example https://pay.example.com. Add this site's domain under Domains in PipraPay so the return and webhook URLs are accepted.
- `api_key` (password), required — API Key. From Brand Settings > API in PipraPay. It needs the Create Payment and Verify Payment permissions.
- `currency` (select) — Charge currency. Must be enabled for your brand in PipraPay. Invoices in other currencies are converted using your exchange rates.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
