# Contributing to AfroPay

Thank you for your interest in contributing to AfroPay, an open-source Cardano (ADA) payment gateway designed to empower African merchants with seamless, secure, and compliant payment solutions. This guide outlines how to contribute to our project, including forking, submitting pull requests, coding standards, and engaging with our community. AfroPay is licensed under Apache-2.0, and we encourage contributions from the Cardano ecosystem to drive real-world adoption.

## Getting Started

1. **Fork the Repository**: Fork the AfroPay repository on GitHub to your own account:
   ```
   https://github.com/ikeoffiah/afropay
   ```
2. **Clone Your Fork**: Clone your fork to your local machine:
   ```bash
   git clone https://github.com/your-username/afropay.git
   cd afropay
   ```
3. **Set Up Upstream**: Add the main repository as an upstream remote to stay in sync:
   ```bash
   git remote add upstream https://github.com/ikeoffiah/afropay.git
   ```
4. **Create a Branch**: Create a branch for your feature or bugfix:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Prerequisites

To contribute, ensure you have the following installed:
- **Node.js** (>= 18.x) for backend services and JavaScript SDK.
- **Python** (>= 3.10) for Python SDK.
- **Flutter** (>= 3.x) for mobile integrations.
- **Cardano Wallet** (e.g., Nami, Eternl, Flint) for testing on Cardano testnet.
- Access to a Cardano node or API provider (e.g., Blockfrost, Koios).

Refer to the [Self-Hosting Guide](docs/self-hosting.md) in the repository for detailed setup instructions, including CI/CD and monitoring.

## Development Guidelines

### Code Style
- **JavaScript/Node.js**: Adhere to [Airbnb's JavaScript Style Guide](https://github.com/airbnb/javascript). Use ESLint (configured in `.eslintrc.json`).
- **Python**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/). Use Flake8 for linting.
- **Flutter/Dart**: Follow [Dart's Effective Dart Style Guide](https://dart.dev/guides/language/effective-dart/style).
- **React**: Use functional components and hooks; follow Airbnb's React guidelines; use Tailwind CSS for styling.
- **File Naming**: Use kebab-case (e.g., `payment-processor.js`, `hosted-checkout.dart`).
- **Comments**: Use JSDoc for JavaScript, docstrings for Python, and clear comments for Flutter/Dart and React code.
- **Cardano-Specific**: Ensure compatibility with CIP-30 wallet connectors and Cardano libraries (e.g., `cardano-serialization-lib`).

### Testing
- Write unit tests for new features:
  - JavaScript: Use Jest (`npm test`).
  - Python: Use pytest (`pytest`).
  - Flutter: Use Flutter's testing framework (`flutter test`).
- Aim for >80% test coverage. Check coverage with:
  ```bash
  npm run coverage  # JavaScript
  pytest --cov  # Python
  flutter test --coverage  # Flutter
  ```
- Test Cardano transactions on the Cardano testnet using wallets like Nami or Eternl.

### Commit Messages
We use [Conventional Commits](https://www.conventionalcommits.org/) to ensure clear, consistent, and machine-readable commit messages. This helps with automated changelog generation and project maintenance.

#### Commit Message Structure
```
<type>(<scope>): <short description>
<BLANK LINE>
<optional body>
<BLANK LINE>
<optional footer>
```

- **Type**: Indicates the nature of the change. Common types include:
  - `feat`: A new feature (e.g., adding QR code generation).
  - `fix`: A bug fix (e.g., resolving webhook timeout).
  - `docs`: Documentation updates (e.g., updating SDK guides).
  - `style`: Code style changes (e.g., formatting, no functional changes).
  - `refactor`: Code refactoring without changing functionality.
  - `test`: Adding or updating tests.
  - `chore`: Maintenance tasks (e.g., updating dependencies).
- **Scope**: Specifies the module or component (e.g., `checkout`, `sdk-js`, `dashboard`, `woocommerce`, `webhook`).
- **Short Description**: A concise summary (50 characters or less).
- **Body** (optional): Detailed explanation of the change, including motivation and context. Use bullet points for clarity if needed.
- **Footer** (optional): References issues or bounties (e.g., `Fixes #123` or `Closes #456`).

#### Examples
- Adding a new feature:
  ```
  feat(checkout): add QR code generation for mobile payments

  Implemented QR code generation for in-store and WhatsApp payments.
  - Uses cardano-serialization-lib for address encoding.
  - Tested with Nami and Eternl wallets on Cardano testnet.
  - Added unit tests with 85% coverage.

  Closes #45
  ```
- Fixing a bug:
  ```
  fix(webhook): resolve timeout issue in payment status updates

  Fixed webhook timeout by increasing retry attempts to 3.
  - Updated retry logic in payment-processor.js.
  - Added logging for failed attempts.
  - Tested with Blockfrost API on testnet.

  Fixes #78
  ```
- Updating documentation:
  ```
  docs(sdk): update JavaScript SDK integration guide

  Added examples for creating payment links and handling webhooks.
  - Included Nami wallet integration steps.
  - Clarified API key setup.

  Closes #92
  ```

#### Best Practices
- Keep commits small and focused on a single change.
- Use present tense in the description (e.g., "add" not "added").
- Reference GitHub issues in the footer for traceability.
- Run `npm run lint` or equivalent to ensure code style before committing.

### Project Structure
- `backend/`: Node.js/Express or Python/FastAPI for API services and transaction orchestration.
- `sdk/`: JavaScript, Python, and Flutter SDKs for developer integrations.
- `dashboard/`: React-based merchant dashboard for transaction and payout monitoring.
- `plugins/`: E-commerce plugins (e.g., WooCommerce).
- `docs/`: API specs, SDK guides, and self-hosting instructions.

## Submitting a Pull Request
1. **Install Dependencies**:
   ```bash
   # Backend (Node.js)
   npm install
   # Python SDK
   pip install -r requirements.txt
   # Merchant Dashboard (React)
   cd dashboard
   npm install
   ```
2. **Push Your Changes**: Push your branch to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
3. **Open a Pull Request**: Create a PR from your branch to the main repository’s `main` branch.
4. **Describe Your Changes**: Include:
   - Purpose of the PR (e.g., new feature, bug fix).
   - Related GitHub issue(s).
   - Screenshots/logs for UI or Cardano transaction changes.
   - Testing instructions (e.g., “Test with Nami wallet on Cardano testnet”).
5. **Code Review**: At least one maintainer will review your PR. Address feedback promptly.
6. **CI Checks**: Ensure all CI checks (linting, tests, builds) pass.

## Reporting Issues
- Use GitHub Issues to report bugs or suggest features.
- For bugs, provide:
  - Steps to reproduce.
  - Expected vs. actual behavior.
  - Environment details (e.g., Node.js version, OS, wallet, Cardano testnet/mainnet).
- For feature requests, describe the use case and potential impact on African merchants or Cardano adoption.

## Community & Support
- **Docs**: Find API specs, SDK guides, and tutorials in the `docs/` directory or at [docs/](docs/).
- **Community**: Join our Discord (TBD) or engage via GitHub Issues.
- **Bounties**: Check the “bounty” label in GitHub Issues for prioritized tasks (e.g., new wallet integrations, plugin development). To claim a bounty, comment on the issue and await maintainer approval.
- **Premium Support**: Enterprises seeking custom integrations or SLAs can contact us at [support email TBD].

## Running the Project Locally
1. Configure environment variables in `.env` based on `.env.example` (e.g., Cardano node API keys, webhook secrets).
2. Run the development server:
   ```bash
   npm run start  # Node.js backend
   python main.py  # Python backend
   cd dashboard && npm start  # React dashboard
   ```
3. Access the merchant dashboard at `http://localhost:3000` and test checkout flows using a Cardano testnet wallet.

## Self-Hosting
AfroPay supports self-hosting for merchants and developers. Follow the [Self-Hosting Guide](docs/self-hosting.md) for instructions on setting up the gateway, dashboard, and CI/CD pipelines.

## Thank You
Your contributions help drive Cardano’s real-world adoption in Africa. Whether it’s code, documentation, or feedback, every effort counts toward empowering merchants with accessible, secure, and compliant ADA payments.
