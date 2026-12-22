# Swoop Funding UI Test Automation Framework

An end-to-end UI test automation framework built with **Cypress** and JavaScript using the **Page Object Model (POM)** design pattern. It validates core funding onboarding workflows on the [Swoop Funding](https://swoopfunding.com) web application, separating element locators, reusable browser utilities, test data fixtures, and test specifications for maintainability and scalability.

---

## Key Features

- **Page Object Model (POM) Architecture:** Encapsulates page-specific selectors inside dedicated classes (`cypress/pages/`), with inheritance support (e.g., `VehicleFinance` extending `improveCashFlowFundingRequirements`) to share common navigation controls.
- **Data-Driven Testing via Fixtures:** Decouples test inputs from test logic using external JSON datasets (`improveCashFlow.json`, `vehicleFinance.json`, `profileDetails.json`).
- **Centralized UI Utility Layer:** Provides a reusable `Utility` wrapper (`cypress/utility.js`) around Cypress commands with built-in explicit timeouts, visibility assertions, dropdown text selection, and URL verification.
- **Cross-Origin & Failure Diagnostics:** Configured with `chromeWebSecurity: false` for seamless navigation across external sign-up flows and automatic screenshot capture on test failure.

---

## Project Structure

```text
POM-UI-Automation-JS-main/
├── cypress/
│   ├── fixtures/                                   # External JSON test data
│   │   ├── improveCashFlow.json                    # Cash flow funding inputs
│   │   ├── profileDetails.json                     # Applicant contact & company details
│   │   └── vehicleFinance.json                     # Vehicle loan & business finance inputs
│   ├── integration/                                # Test specifications
│   │   └── joinswoop.spec.js                       # End-to-end user journey test suite
│   ├── pages/                                      # Page Object classes (locators)
│   │   ├── createAccount.js                        # Sign-up & personal details page
│   │   ├── goals.js                                # Funding goal selection page
│   │   ├── improveCashFlowFundingRequirements.js   # Cash flow questionnaire page
│   │   ├── joinpage.js                             # Landing page entry controls
│   │   └── vehicleFinance.js                       # Vehicle finance & business details page
│   ├── plugins/
│   │   └── index.js                                # Cypress plugin hooks
│   ├── support/
│   │   ├── commands.js                             # Custom Cypress commands
│   │   └── index.js                                # Global support configuration
│   └── utility.js                                  # Reusable Cypress action & assertion helpers
├── cypress.json                                    # Cypress configuration (baseUrl, timeouts, reporting)
├── package.json                                    # Project metadata and npm test scripts
└── README.md                                       # Project documentation
```

---

## Test Coverage

All automated scenarios are implemented in `cypress/integration/joinswoop.spec.js`:

| Test Case | Workflow Covered | Key Validations |
| :--- | :--- | :--- |
| **Improve Cashflow and funding requirements** | Navigates from landing page to Goals, selects *Improve cashflow*, completes the funding questionnaire (`improveCashFlow.json`), and populates applicant sign-up fields (`profileDetails.json`). | Verifies `/goals` and `/improve-cashflow/sign-up` URL transitions, dropdown/radio selections, and `Sign Up` button visibility. |
| **Vehicle Finance** | Selects *Vehicle finance* on the Goals page, completes vehicle specifications and business financial details (`vehicleFinance.json`), and populates applicant sign-up details (`profileDetails.json`). | Verifies multi-step form progression, conditional VAT/profitability inputs, and `Sign Up` button visibility. |

---

## Prerequisites

- **Node.js** (v14 or higher recommended)
- **npm** (comes bundled with Node.js)
- **Google Chrome** browser installed locally (configured as the target browser in `package.json`)

---

## Installation

1. Clone or extract the repository and navigate into the project root:
   ```bash
   cd POM-UI-Automation-JS-main
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

---

## Running Tests

### Run in Headless Mode (CI / Terminal)
Executes all spec files in Chrome without opening the browser UI:
```bash
npm run test:headless
```

### Run in Headed Mode (Browser Visible)
Executes all spec files in a visible Chrome window for debugging and visual verification:
```bash
npm test
```

### Open Cypress Interactive Test Runner
Launch the Cypress GUI to run or inspect individual tests interactively:
```bash
npx cypress open
```

---

## Configuration

Global test runner settings are defined in `cypress.json`:

- **`baseUrl`:** `https://swoopfunding.com`
- **`chromeWebSecurity`:** `false` (allows seamless handling of multi-domain redirects)
- **`requestTimeout`:** `10000` ms
- **`screenshotOnRunFailure`:** `true` (automatically saves failure screenshots under `cypress/screenshots/`)
- **`video`:** `false` (disables video recording for faster local and CI runs)

---

## Notes for Maintenance

- **Case-Sensitive Imports:** On Linux/CI environments, ensure import

