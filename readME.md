# Insurance Claim Processing RPA Bot 🤖📄

## 📌 Project Overview
This Robotic Process Automation (RPA) project automates the validation and processing of simple insurance claims. Built using **UiPath Studio**, the bot reads incoming claim requests from PDF files, cross-references the claimant's details against a company database, applies business approval logic, and automatically generates a customized PDF response letter.

## ⚙️ Features & Workflow
1. **Data Extraction:** Iterates through a folder of Claim PDFs and extracts the Customer Name, Policy Number, and Claim Amount.
2. **Database Lookup:** Searches for the extracted Policy Number in `database.xlsx`.
3. **Data Cleaning:** Uses Regular Expressions (Regex) to clean ordinal date suffixes (e.g., "31st", "2nd") to parse complex dates accurately.
4. **Business Logic Evaluation:** 
   A claim is **Approved** ONLY IF:
   * The Policy is Active (`IsActive = "Yes"`).
   * The Policy has not expired (`ExpiryDate >= Today`).
   * The Claim Amount is less than or equal to the `SumAssured`.
   * *Otherwise, the claim is Rejected.*
5. **Document Generation:** Dynamically edits a Word template (`Template.docx`) with the customer's name and the final verdict, then exports the final response as a PDF.

## 🛠️ Prerequisites
To run this project, you will need:
* [UiPath Studio](https://www.uipath.com/) installed.
* The following UiPath dependencies (automatically resolved via `project.json`):
  * `UiPath.Excel.Activities`
  * `UiPath.PDF.Activities`
  * `UiPath.Word.Activities`

## 🚀 Setup & Execution
1. Clone this repository to your local machine.
2. Open **UiPath Studio** and click **Open**.
3. Navigate to the cloned folder and select the `project.json` file.
4. Ensure the `Claims/` folder contains sample PDF claims. (A few mock PDFs are provided).
5. Click **Run** in UiPath Studio.
6. Check the project directory for the newly generated `Response_[CustomerName].pdf` files!

## 📂 Project Structure
* `Main.xaml` - The main workflow containing the automation logic.
* `database.xlsx` - The mock database containing policy details.
* `Template.docx` - The boilerplate response letter used for generating verdicts.
* `project.json` - UiPath project configuration and dependencies.
* `Claims/` - Directory containing incoming mock claim PDFs.