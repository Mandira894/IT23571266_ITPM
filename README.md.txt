Singlish to Sinhala Transliteration Testing Project

This project contains automated functional and UI test scenarios for the SwiftTranslator application. The goal is to evaluate the accuracy, stability, and usability of the Singlish-to-Sinhala conversion process using the Playwright testing framework.

Prerequisites

Before running the tests, ensure you have the following installed on your local machine:

Node.js: Recommended version 16 or higher.

npm: Usually comes with Node.js.

Installation
Navigate to the project directory (where this README.md is located).

Install the necessary dependencies, including Playwright and its browser binaries, by running:
npm install
npx playwright install

Running the Tests
You can execute the automated test scenarios using the following commands:

To run all tests (Positive, Negative, and UI):
npx playwright test

To run a specific test file:
npx playwright test tests/positive.spec.js
npx playwright test tests/negative.spec.js
npx playwright test tests/ui.spec.js

To run tests in headed mode (to see the browser in action):
npx playwright test --headed

To view the test report after execution:
npx playwright show-report

Test Coverage

This project includes the following test suites:


positive.spec.js: Focuses on accuracy validation for standard Singlish inputs, including simple, compound, and complex sentences, greetings, and varying tenses.


negative.spec.js: Focuses on robustness validation by testing joined words, random characters, and very long inputs to see how the system handles messy or unusual data.


ui.spec.js: Verifies the real-time output update behavior, ensuring Sinhala text appears automatically as the user types.

Project Structure
tests/: Directory containing all .spec.js test files.

playwright.config.js: Configuration file for the Playwright framework.

package.json: Contains project dependencies and scripts.