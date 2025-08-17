# Changelog

All notable changes to the AfroPay project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). AfroPay is a fully open-source Cardano (ADA) payment gateway licensed under Apache-2.0, designed to empower African merchants with seamless payment solutions.

## [Unreleased]
### Added
- Initial project setup with hosted checkout and payment links for "Pay with ADA" flows.
- CIP-30-compatible Cardano wallet connectors (e.g., Nami, Eternl, Flint) for browser and mobile payments.
- QR code generation for in-store and mobile-based transactions (e.g., WhatsApp, Instagram sales).
- JavaScript/Node.js and Python SDKs with webhook support for order status, refunds, and settlements.
- WooCommerce plugin for e-commerce integration.
- React-based merchant dashboard for transaction monitoring, payouts, fees, and exportable reports.
- Local currency pricing with time-boxed quotes to mitigate ADA volatility.
- Non-custodial payment flows with optional managed settlement via off-ramp partners.
- Security framework with observability (metrics/tracing) and secure key handling.

### Planned
- Flutter SDK for mobile app integrations (target: Q2 2026).
- Shopify plugin and additional e-commerce integrations (target: Q2 2026).
- Multi-wallet support for broader Cardano wallet compatibility (target: Q3 2026).
- Advanced analytics and enterprise-grade SLAs for merchants (target: Q4 2026).
- Compliance features: KYB verification, audit logs, and regional policy alignment.
- Fiat off-ramp integrations with additional regional partners (target: Q3 2026).
- Testnet launch with hosted checkout and WooCommerce plugin (target: Q1 2026).
- Mainnet launch with production-ready features (target: Q2 2026).

## [0.1.0] - TBD
### Added
- Project scaffolding with `README.md`, `CONTRIBUTING.md`, `LICENSE`, and `CODE_OF_CONDUCT.md`.
- Initial API spec for checkout and payment status endpoints using Node.js/Express or Python/FastAPI.
- Basic transaction building with `cardano-serialization-lib` and integration with Cardano node providers (e.g., Blockfrost, Koios).
- Draft security whitepaper outlining non-custodial flows and audit plans.
- Initial setup for React-based merchant dashboard and WooCommerce plugin.

### Fixed
- N/A (initial release).

### Changed
- N/A (initial release).

### Removed
- N/A (initial release).
