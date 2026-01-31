📘 Playwright Excel-Driven Test Automation

This project uses Playwright with Node.js to run automated tests by reading test cases from an Excel (.xlsx) file. It is designed for UI / Functional test execution using structured Excel data.

🧰 Tech Stack

Node.js

Playwright

xlsx (Excel reader)

JavaScript

📁 Project Structure
IT23319592/
│
├── data/
│   └── IT23319592.xlsx        # Test case Excel file
│
├── scripts/
│   └── readExcel.js           # Excel reading logic
│
├── tests/
│   └── translator.spec.js     # Playwright test cases
│
├── playwright.config.js
├── package.json
└── README.md




📊 Excel File Requirements

File must be placed inside the data/ folder

File name must exactly match the name used in code
(case-sensitive, no extra spaces)

Sheet name must match the value used in readExcel.js

Example:

const filePath = path.join(__dirname, "..", "data", "IT23319592.xlsx");

⚙️ Installation
npm install
npx playwright install


▶️ Run Tests
npx playwright test


Run tests with UI:

npx playwright test --ui

📄 View HTML Report

After test execution:

npx playwright show-report


❗ Common Errors & Fixes
🔴 ENOENT: no such file or directory

Cause: Excel file not found
Fix:

Check file exists in data/

Verify file name and extension

Ensure no extra spaces in filename

ls data


🔴 Sheet not found

Cause: Sheet name mismatch
Fix: Match sheet name exactly (including spaces)

const sheetName = "Test cases";

🔴 No tests found

Cause: Test data failed to load
Fix: Resolve Excel path or sheet issues first


✅ Features

Excel-based test case management

Automated UI and Functional testing

Clear error handling for missing files/sheets

HTML test reports

👤 Author

Lahiru Piyumal


