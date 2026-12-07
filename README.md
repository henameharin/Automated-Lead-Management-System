# AI-Powered Automated Lead Management System

## 1. Project Overview
The AI-Powered Automated Lead Management System is developed using n8n to automate customer lead collection, storage, analysis, and follow-up recommendations.

It uses Google Gemini AI to analyse customer requirements and identify potential leads, reducing manual work and improving lead management.

## 2. Project Objective
- Automate customer lead collection.
- Store customer information systematically.
- Analyse leads using Artificial Intelligence.
- Identify lead quality and priority.
- Generate suitable follow-up recommendations.

## 3. Technologies Used
- **n8n:** Workflow automation platform.
- **Google Sheets:** Customer data storage.
- **Google Gemini AI:** AI-powered lead analysis.
- **Basic LLM Chain:** Connects the AI model to the workflow.

## 4. Workflow Architecture

Form Submission → Google Sheets → Basic LLM Chain → Google Gemini AI → Google Sheets

## 5. Key Features
1. Customer Registration Form
2. Automatic Data Storage
3. AI-Based Lead Analysis
4. Lead Quality Identification
5. Priority Classification
6. Follow-up Recommendations
7. AI Report Storage

## 6. How It Works
1. Customers submit their details through a form.
2. The submitted information is stored in Google Sheets.
3. The Basic LLM Chain sends customer details to Google Gemini AI.
4. Gemini analyses the lead and generates a report.
5. The AI-generated report is saved in Google Sheets.

## 7. Testing and Results
The workflow was successfully tested using sample customer details. All connected nodes executed successfully, and the AI-generated lead analysis report was stored in Google Sheets.

## 8. Expected Output
- Customer Information
- Lead Quality (Hot / Warm / Cold)
- Lead Priority
- Customer Requirement Summary
- Recommended Follow-up Actions

## 9. Future Enhancements
- Automatic email notifications.
- Telegram follow-up alerts.
- Lead performance dashboard.
- Advanced lead scoring.

## 10. Project Files
- n8n Workflow JSON Export
- Project Documentation
- Workflow Screenshots

## 11. Conclusion
This project demonstrates how AI and workflow automation can simplify lead management. It reduces repetitive manual tasks and helps organise customer information with AI-generated insights.

**Developed as part of an academic assignment.**
