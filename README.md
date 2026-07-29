 QA Intern Assignment

 Project Overview

This project contains both Manual Testing and Selenium Automation Testing for authentication-related scenarios.

 Website Tested
https://automationexercise.com

 Tools Used:
- Python
- Selenium
- Chrome
- WebDriver Manager
- PyCharm
- Microsoft Excel (Manual Test Cases)

 Manual Testing Deliverables:
- Manual Test Cases
- Boundary Test Cases
- Test Data
- Assumptions

Automation Test Cases:
- Successful Registration
- Duplicate Email Registration
- Successful Login
- Invalid Login
- Access Without Login

Project Structure

QA-Intern-Assignment/
│
├── ManualTestCases.md
├── BoundaryTestCases.md
├── TestData.csv
├── Assumptions.md
├── README.md
├── Evidence.docx
│
└── Automation/
    ├── driver.py
    ├── config.py
    ├── registration.py
    ├── duplicate_registration.py
    ├── login.py
    ├── invalid_login.py
    ├── dashboard.py
    └── requirements.txt

 How to Run:
1. Install the required packages:

pip install -r requirements.txt

2. Run any automation script:

python registration.py
Author
Tanu