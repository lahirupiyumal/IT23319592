🧪 Playwright Excel-Driven Test Automation Framework
A structured and scalable test automation framework built using Playwright and Node.js, enabling automated UI and functional testing driven by Excel-based test cases.

📌 Overview
This project demonstrates how automated tests can be dynamically executed using data stored in an Excel (.xlsx) file. The framework reads test cases from Excel, processes them via a reusable utility, and executes them using Playwright.

It is designed to support positive, negative, UI, and functional test scenarios in a clean and maintainable way.

🛠 Technology Stack
Node.js
Playwright
JavaScript (ES6)
xlsx (Excel file processing)

📂 Project Structure
IT23315150/
│
├── data/
│ └── IT23319592.xlsx # Excel file containing test cases
│
├── scripts/
│ └── readExcel.js # Utility to read and parse Excel data
│
├── tests/
│ └── translator.spec.js # Playwright automated test cases
│
├── playwright.config.js
├── package.json
└── README.md

📊 Excel Test Case Format
Excel file must be placed inside the data/ directory
File name and sheet name must exactly match the values used in code
Sheet names are case-sensitive and may include spaces




⚙️ Setup Instructions
1️⃣ Install dependencies
 
npm install

2️⃣ Install Playwright browsers
 
npx playwright install


▶️ Executing Tests
Run all tests:

 
npx playwright test

Run tests with interactive UI:

 
npx playwright test --ui


📄 Test Report
After execution, generate and view the HTML report:

 
npx playwright show-report

❗ Common Issues & Troubleshooting
🔴 File Not Found (ENOENT)
Cause: Excel file path or name is incorrect
Resolution:

Ensure the file exists in the data/ folder
Verify file name, extension, and casing
 
ls data


🔴 Sheet Not Found
Cause: Sheet name mismatch
Resolution:

Confirm the sheet name matches exactly (including spaces)

🔴 No Tests Found
Cause: Test data failed to load
Resolution:

Fix Excel file path or sheet issues before re-running tests

✅ Key Features
Excel-driven test execution
Modular and reusable test utilities
Supports UI and functional testing
Clear error handling
HTML reporting
Easy to extend for additional test cases

📈 Use Cases
Academic test automation projects
UI regression testing
Data-driven functional testing
Software quality assurance demonstrations

👤 Author
Lahiru Piyumal
