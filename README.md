# IT23605534_ITPM_Assignment

## Project Title
Automated Testing for Singlish to Sinhala Transliteration System

## 🔗 Application Under Test
https://www.pixelssuite.com/chat-translator


## 🛠️ Technologies Used
- Python  
- Playwright (UI Automation)  
- OpenPyXL (Excel handling)

## Installation

Open Command Prompt inside the project folder and run:

-pip install -U pip
-pip install playwright openpyxl
-playwright install

##  How to Run the Project

Run the following command:

python IT23605534_test_automation.py --excel "D:\IT23605534\IT23605534_Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 10000 --type-delay-ms 120 --slow-mo-ms 400 --keep-open


---

##  Output
- Results are automatically written to the Excel file  
- Columns updated:
  - Actual Output  
  - Status (PASS / FAIL)  

---

##  Test Case Details
- Total Test Cases: 50  
- Test Type: Negative Testing  
- Focus: Identifying incorrect transliterations of Singlish inputs

---

## Covered Scenarios
-Question forms
-Command forms
-Greetings
-Requests & Responses
-Repeated words
-Punctuation usage
-Romanization / spelling variations
-English word insertions
-Multi-word English phrases
-Digital terms & app names
-Abbreviations & acronyms
-Numbers, currency, dates & time formats
-Slang and casual phrases
-Emojis and online identifiers






