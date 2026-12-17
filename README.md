# n8n-automation-Customer
To automate customer feedback analysis, reduce manual effort, identify customer sentiment, and generate structured reports that help businesses understand customer satisfaction and make data-driven decisions.

# 🤖 AI Customer Feedback Sentiment Analysis & Automated Reporting

An AI-powered customer feedback sentiment analysis and reporting automation project built using **n8n, Google Gemini AI, Google Drive, Google Sheets, and Gmail**.

This workflow automatically analyzes customer feedback, classifies sentiments, calculates statistical insights, stores results in Google Sheets, and sends the final report through email.

## 📌 Project Overview

Understanding customer feedback is important for improving customer satisfaction and business performance.

This project automates the entire feedback analysis process using AI and workflow automation.

Google Gemini AI analyzes customer feedback and classifies it into three categories:

- 😊 Positive
- 😞 Negative
- 😐 Neutral

The workflow also generates confidence scores and explanations for each sentiment prediction.

## 🚀 Workflow Architecture

1. Manual Trigger
2. Download Customer Feedback Excel File from Google Drive
3. Extract Data from Excel
4. Validate Customer Data
5. Loop Through Customer Feedback
6. Generate AI Prompt
7. Analyze Sentiment Using Google Gemini AI
8. Prepare Detailed Results
9. Calculate Sentiment Statistics
10. Store Results in Google Sheets
11. Download Final Report
12. Send Report Through Gmail

## ✨ Key Features

- Automated customer feedback extraction from Google Drive.
- Excel data processing and validation.
- AI-powered sentiment analysis using Google Gemini.
- Sentiment classification into Positive, Negative, and Neutral.
- Confidence score generation.
- AI-generated explanations for sentiment predictions.
- Automated statistical calculations.
- Detailed results storage in Google Sheets.
- Statistical summary generation.
- Automated email report delivery using Gmail.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Google Gemini AI | Sentiment Analysis |
| Google Drive | File Management |
| Google Sheets | Data Storage and Reporting |
| Gmail | Email Automation |
| JavaScript | Data Validation and Processing |

## 🔄 Workflow Execution

### 1. Manual Trigger
Starts the workflow when the user clicks Execute Workflow.

### 2. Download File
Downloads customer feedback data from Google Drive in Excel format.

### 3. Extract from File
Extracts customer records from the Excel spreadsheet.

### 4. Validate Customer Data
Checks whether Customer ID, Date, and Feedback fields contain valid data.

### 5. Loop Over Items
Processes customer feedback records individually.

### 6. Google Gemini AI
Analyzes customer feedback and classifies sentiment into Positive, Negative, or Neutral.

### 7. Prepare Detailed Results
Processes AI responses and extracts structured JSON data.

### 8. Calculate Statistics
Calculates:
- Total Feedback
- Positive Feedback
- Negative Feedback
- Neutral Feedback
- Positive Percentage
- Negative Percentage
- Neutral Percentage
- Average Confidence Score

### 9. Google Sheets Integration
Stores detailed sentiment analysis and statistical summaries in separate spreadsheet tabs.

### 10. Gmail Automation
Downloads the final report and sends it as an email attachment.

## 📊 Expected Output

### Detailed Sentiment Analysis

| Customer ID | Sentiment | Confidence |
|---|---|---|
| C001 | Positive | 0.95 |
| C002 | Negative | 0.92 |
| C003 | Neutral | 0.88 |

### Statistical Summary

| Metric | Description |
|---|---|
| Total Feedback | Total analyzed records |
| Positive | Positive feedback count |
| Negative | Negative feedback count |
| Neutral | Neutral feedback count |
| Positive % | Positive sentiment percentage |
| Negative % | Negative sentiment percentage |
| Neutral % | Neutral sentiment percentage |
| Average Confidence | Average AI confidence score |

*Sample output for demonstration purposes.*

## 📁 Project Structure

```text
AI-Customer-Feedback-Sentiment-Automation/
│
├── workflows/
│   └── customer-feedback-sentiment.json
│
├── sample-data/
│   └── customer_feedback_sample.xlsx
│
├── screenshots/
│   └── workflow-overview.png
│
├── README.md
│
└── .gitignore
```

## ⚙️ Setup Instructions

### Prerequisites

- n8n (Cloud or Self-hosted)
- Google Account
- Google Gemini API Key
- Google Drive Access
- Google Sheets Access
- Gmail Access

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/AI-Customer-Feedback-Sentiment-Automation.git
```

### Step 2: Import Workflow

1. Open your n8n dashboard.
2. Select Import from File.
3. Upload the workflow JSON file.
4. Open the imported workflow.

### Step 3: Configure Credentials

Configure the following credentials in n8n:

- Google Drive OAuth2
- Google Gemini API
- Google Sheets OAuth2
- Gmail OAuth2

### Step 4: Configure Google Drive

Upload your customer feedback Excel file to Google Drive and configure its file ID in the workflow.

### Step 5: Configure Google Sheets

Create a Google Spreadsheet with two sheets:

- Detailed Results
- Statistical Summary

Configure the spreadsheet ID and sheet details in n8n.

### Step 6: Execute Workflow

Click Execute Workflow to start the automated customer feedback analysis.

## 🔐 Security

- Never upload API keys or passwords to GitHub.
- Do not publish OAuth credentials.
- Avoid uploading confidential customer information.
- Keep sensitive environment variables private.
- Configure credentials directly inside n8n.

## 🎯 Project Objectives

- Automate customer feedback analysis.
- Reduce manual sentiment classification.
- Generate meaningful customer insights.
- Improve reporting efficiency.
- Demonstrate practical AI-powered workflow automation.

## 🔮 Future Enhancements

- Real-time customer feedback analysis.
- Power BI dashboard integration.
- Slack and WhatsApp notifications.
- Advanced emotion detection.
- Customer satisfaction trend analysis.
- CRM integration.

**Built with n8n + Google Gemini AI + JavaScript**
