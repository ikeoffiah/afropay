# AfroPay

AfroPay is a fully open-source payment gateway designed to empower African merchants to accept Cardano (ADA) payments seamlessly, both online and offline. Built for low friction, compliance, and developer-friendliness, AfroPay drives real-world Cardano adoption by providing production-ready tools for e-commerce, in-store transactions, and cross-border sales. All code, SDKs, plugins, and documentation are released under the [Apache-2.0 license](LICENSE), encouraging community contributions and self-hosting.

## Features

- **Hosted Checkout & Payment Links**: One-click "Pay with ADA" pages and sharable links for invoices, WhatsApp, or social media sales.
- **Cardano Wallet Support**: CIP-30-compatible connectors for popular browser and mobile wallets (e.g., Nami, Eternl, Flint).
- **QR Code & Mobile Payments**: Auto-generated QR codes for in-store or mobile-based transactions.
- **Developer-Friendly APIs & SDKs**: JavaScript/Node.js, Python, and Flutter SDKs with webhooks for order status, refunds, and settlements.
- **E-commerce Integrations**: WooCommerce plugin; hosted checkout for Shopify-like platforms; roadmap for additional integrations.
- **Merchant Dashboard**: Open-source React-based dashboard for tracking transactions, payouts, fees, and generating exportable reports.
- **Pricing & FX**: Display ADA prices in local currencies with time-boxed quotes to mitigate volatility.
- **Compliance & Risk Tools**: KYB support, refund handling, anomaly detection, and audit logs.
- **Non-Custodial**: Merchants control their own Cardano addresses or opt for managed settlement via partners.

## Architecture

AfroPay is designed with modularity, security, and scalability in mind. Below is the high-level architecture:

- **Frontend**: Hosted checkout pages, QR code generators, and CIP-30 wallet connectors built with React and Tailwind CSS.
- **Backend**: Node.js/Express or Python/FastAPI for API services, handling transaction orchestration and webhook events.
- **Cardano Integration**: Uses `cardano-serialization-lib` for transaction building and signing, connecting to Cardano nodes via providers like Blockfrost or Koios.
- **Merchant Dashboard**: React-based UI for transaction monitoring, reporting, and team management.
- **Off-Ramp Partners**: Integrations with fiat settlement providers for optional auto-conversion to local currencies.
- **Security**: Non-custodial by default, with secure key handling, observability (metrics/tracing), and regular third-party audits.

## Getting Started

### Prerequisites

- **Node.js** (>= 18.x) for backend services and JavaScript SDK.
- **Python** (>= 3.10) for Python SDK.
- **Flutter** (>= 3.x) for mobile integrations.
- **Cardano Wallet** (e.g., Nami, Eternl, Flint) for testing on Cardano testnet.
- Access to a Cardano node or API provider (e.g., Blockfrost, Koios).

### Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/ikeoffiah/afropay.git
   cd afropay
   ```

2. **Install Dependencies**:
   ```bash
   # Backend (Node.js)
   npm install

   # Python SDK
   pip install -r requirements.txt

   # Merchant Dashboard (React)
   cd dashboard
   npm install
   ```

3. **Configure Environment Variables**:
   - Copy `.env.example` to `.env` and add your Cardano node API keys (e.g., Blockfrost), webhook secrets, and other settings.

4. **Run the Development Server**:
   ```bash
   # Node.js backend
   npm run start

   # Python backend
   python main.py

   # Merchant Dashboard
   cd dashboard && npm start
   ```

5. **Test the Application**:
   - Access the merchant dashboard at `http://localhost:3000`.
   - Test checkout flows using a Cardano testnet wallet (e.g., Nami or Eternl).

### Self-Hosting

AfroPay is fully open source, allowing merchants and developers to self-host the gateway and dashboard. Follow the [Self-Hosting Guide](docs/self-hosting.md) for detailed instructions on setting up CI/CD pipelines, monitoring, and Cardano node integration.

## Usage

### Accepting Payments

- **Hosted Checkout**: Embed the AfroPay button in your website:
  ```html
  <button onclick="afroPay.checkout({ orderId: '123', amount: '10 ADA' })">Pay with ADA</button>
  ```
- **Payment Links/QR Codes**: Generate links or QR codes via the merchant dashboard for in-store or social media sales.
- **Monitor Transactions**: View transactions, payouts, and reports in the dashboard.

### Developer Integration

- **JavaScript SDK**:
  ```javascript
  const AfroPay = require('afropay');
  const client = new AfroPay({ apiKey: 'your-api-key' });
  client.createPayment({ orderId: '123', amount: 10, currency: 'ADA' });
  ```
- **Webhooks**: Configure endpoints for real-time updates on payment status, refunds, and settlements.
- **WooCommerce Plugin**: Install from the [releases page](https://github.com/ikeoffiah/afropay/releases) and follow the [integration guide](docs/woocommerce-integration.md).

## Contributing

We welcome contributions from the Cardano community! To get started:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/) (e.g., `feat(checkout): add QR code generation`).
4. Push to your branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on coding standards, testing, commit style, and bounties for key features.

## Roadmap

- **Q1 2026**: Testnet launch with hosted checkout and WooCommerce plugin.
- **Q2 2026**: Mainnet launch, Flutter SDK, and Shopify integration.
- **Q3 2026**: Multi-wallet support and additional off-ramp partners.
- **Q4 2026**: Advanced analytics and enterprise-grade SLAs.

## Support

- **Docs**: Full API specs, SDK guides, and tutorials at [docs/](docs/).
- **Community**: Join our Discord (TBD) or open a GitHub Issue.
- **Premium Support**: Enterprises can contact [support@afropay.org](mailto:support@afropay.org) for custom integrations and SLAs.
- **Security**: Report vulnerabilities responsibly to [security@afropay.org](mailto:security@afropay.org). Audit summaries are published in the [security/](security/) directory.

## License

AfroPay is licensed under the [Apache-2.0 License](LICENSE). All code, SDKs, plugins, and documentation are freely available for use, modification, and distribution.

## Acknowledgments

- Built for the Cardano ecosystem with support from Project Catalyst.
- Thanks to our pilot merchants in Ghana, Nigeria, Kenya, and South Africa.
- Powered by Cardano libraries and infrastructure providers like Blockfrost and Koios.
