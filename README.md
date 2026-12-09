# Cypress E2E Testing - Automation Exercise

An end-to-end testing project built with Cypress to practise automating user workflows on the [Automation Exercise](https://automationexercise.com/) website.

The project focuses on testing common e-commerce interactions, including user authentication, product browsing, shopping cart operations, and form submissions.

## Test Coverage

The current test suite covers the following scenarios:

| Test | Description |
|---|---|
| 1 | Verify that the homepage loads and key elements are visible. |
| 2 | Register a new user and verify account creation and deletion. |
| 3 | Create an account, log out, and log back in with valid credentials. |
| 4 | Attempt login with invalid credentials and verify the error message. |
| 5 | Search for a product and verify the search results. |
| 6 | Open a product and verify its details. |
| 7 | Add a product to the shopping cart. |
| 8 | Remove a product from the shopping cart. |
| 9 | Submit the Contact Us form and verify the success message. |
| Challenge 1 | Add multiple products to the cart and verify that they appear. |
| Challenge 3 | Subscribe to the newsletter and verify the confirmation message. |

## Technologies

- **JavaScript** - Test implementation.
- **Cypress 15.17.0** - Browser-based end-to-end testing.
- **Node.js and npm** - Project dependencies and execution.

## Project Structure

```text
automation-exercise-cypress/
├── cypress/
│   ├── e2e/
│   │   └── automation-exercise.cy.js
│   ├── fixtures/
│   │   ├── example.json
│   │   └── test-file.txt
│   └── support/
│       ├── commands.js
│       └── e2e.js
├── cypress.config.js
├── package.json
└── package-lock.json
```

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/ariamkidanemariam/automation-exercise-cypress.git
```

Navigate to the project directory:

```bash
cd automation-exercise-cypress
```

Install the dependencies:

```bash
npm install
```

### Running the Tests

Open the Cypress interactive test runner:

```bash
npx cypress open
```

Select **E2E Testing**, choose a browser, and run `automation-exercise.cy.js`.

To run the tests in headless mode:

```bash
npx cypress run
```

## Custom Cypress Command

The project includes a reusable custom login command in `cypress/support/commands.js`.

```javascript
Cypress.Commands.add('login', (email, password) => {
    cy.contains('Signup / Login').click()
    cy.get('[data-qa="login-email"]').type(email)
    cy.get('[data-qa="login-password"]').type(password)
    cy.get('[data-qa="login-button"]').click()
})
```

This command reduces repeated login steps and is used in the authentication tests.

## Testing Approach

The tests interact with the website through Cypress commands and verify application behaviour using assertions.

Examples include:

- Checking that page elements are visible.
- Verifying URL changes after navigation.
- Validating success and error messages.
- Checking that products appear in the shopping cart.
- Testing user registration and authentication workflows.

The registration tests generate unique email addresses using timestamps to reduce conflicts with previously created accounts.

## Current Limitations and Possible Improvements

- Add a working `test` script to `package.json`.
- Move repeated registration steps into reusable custom commands.
- Use fixtures or environment variables for test data.
- Add cleanup steps so test data does not accumulate.
- Improve selectors and reduce reliance on forced clicks.
- Review the global uncaught-exception handler so that unexpected application errors are not silently ignored.
- Add screenshots and test execution reports.
- Add CI execution using GitHub Actions.
- Add negative and boundary scenarios for forms and cart operations.

## Purpose

This project was built to practise browser automation, end-to-end testing, writing assertions, creating reusable Cypress commands, and validating complete user workflows in an e-commerce application.
