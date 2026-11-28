# Daily AI Briefing Automation

### AI-Powered Daily Briefing | n8n · AI Integration (Google Gemini) · JavaScript

An AI-powered workflow automation that collects daily calendar events, important emails, and pending tasks from Google Calendar, Gmail, and Google Sheets. It processes the information using JavaScript and Google Gemini and delivers a structured daily briefing through Gmail.

The objective is to reduce repetitive manual checking across multiple applications and provide a consolidated overview of important daily activities, deadlines, emails, and priorities.

---

## Project Demonstration

Watch the 3 to 4 minutes video demonstration of the Daily AI Briefing Automation:

[**Watch the Project Demonstration on YouTube**](https://youtu.be/mMQBsXZL-9I) - 
 (NOTE: Execution starts at 2:55)

The demonstration covers the workflow architecture, data collection, email filtering, JavaScript processing, AI-powered summarization, final briefing generation, and email delivery.

---

## 1. Project Overview

People often need to check multiple applications every day to stay updated on their schedules, emails, and pending tasks. This information is scattered across different platforms, making daily planning time-consuming.

This project automates that process by integrating three Google services into one workflow.

The workflow is configured to run daily at 8:45 AM (Asia/Karachi) once activated in n8n, and performs the following operations:

1. Retrieves upcoming events from Google Calendar.
2. Retrieves emails from Gmail.
3. Filters potentially important emails using predefined subject keywords.
4. Collects tasks from Google Sheets.
5. Merges and processes the collected information.
6. Categorizes events and tasks based on dates, status, and priority.
7. Uses Google Gemini to summarize relevant email information.
8. Generates a structured daily briefing.
9. Sends the final briefing through Gmail.

A separate error-notification workflow is also included.

---

## 2. Tools and Technologies

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and integrations |
| Google Calendar | Calendar event retrieval |
| Gmail | Email retrieval and briefing delivery |
| Google Sheets | Task data source |
| AI Integration (Google Gemini) | AI-powered email summarization |
| JavaScript | Data processing and briefing generation |

---

## 3. Main Workflow Architecture

The main workflow consists of three data collection branches that eventually combine into one processing pipeline.

![Complete n8n Workflow](01-Daily-Briefing-Workflow-Overview.png)

### Workflow Execution Sequence

**Step 1 — Schedule Trigger**

Initiates the workflow automatically every day at 8:45 AM Pakistan time once the workflow has been activated in n8n.

**Step 2 — Data Collection**

Three branches retrieve information from different Google services:

- **Get Events:** Retrieves up to 7 calendar events within the configured time window.
- **Get Emails:** Retrieves up to 10 emails from Gmail.
- **Fetch Tasks:** Retrieves tasks from Google Sheets, including Task, Due Date, Priority, and Status.

**Step 3 — Email Filtering**

The Funding Filter checks email subjects for these predefined keywords:

- Internship
- Scholarship
- Loan
- Financial Aid

The matching is case-insensitive. Emails that do not match the conditions are excluded from the important-email processing branch.

**Step 4 — Data Merging**

The collected calendar events, filtered emails, and task records are combined for further processing.

**Step 5 — Prepare Briefing**

Processes the collected data using JavaScript, categorizes events and tasks, and calculates task statistics.

**Step 6 — AI Email Summarization**

Google Gemini summarizes the relevant email information according to the configured prompt instructions.

**Step 7 — Build Summary**

Constructs the final daily briefing by organizing all processed information into structured sections.

**Step 8 — Send Summary**

Delivers the completed briefing through Gmail.

---

## 4. Data Collection and Filtering

### Google Calendar

The Get Events node retrieves events from the connected primary Google Calendar.

Current configuration:

- Maximum events: 7
- Time window: Up to one month from the current date
- Retrieved fields: Summary, Start, and End

### Gmail

The Get Emails node retrieves a maximum of 10 emails.

The Funding Filter checks the subject field for the configured keywords.

**Important:** Filtering is based on email subjects, not the complete email body.

The matching emails are passed to the next processing stage.

### Google Sheets

The Fetch Tasks node retrieves task information from the configured spreadsheet.

The required columns are:

- Task
- Due Date
- Priority
- Status

These records are passed to the task-processing stage.

![Fetch Tasks from Google Sheets](09-Fetch-Tasks-from-Google%20Sheets.png)

---

## 5. Prepare Briefing — JavaScript Code Node

The Prepare Briefing node performs the core data-processing operations.

Its responsibilities include:

**1. Date and Time Handling**

Uses the `Asia/Karachi` timezone to prepare date-based information.

**2. Calendar Categorization**

Separates calendar events into:

- Today's Calendar
- Upcoming Events

**3. Task Status Processing**

Identifies unfinished tasks using the statuses:

- Pending
- In Progress

Tasks marked `Done` are treated as completed.

**4. Deadline Categorization**

Categorizes unfinished tasks into:

- Overdue Tasks
- Tasks Due Today
- Tasks Due Tomorrow
- Upcoming Tasks

**5. Priority Ranking**

Ranks unfinished tasks according to the following order:

1. High
2. Medium
3. Low

**6. Task Statistics**

Calculates:

- Total tasks
- Completed tasks
- Unfinished tasks
- Overdue tasks

Completed tasks are identified using the exact status `Done`.

**7. Top Priority Identification**

Identifies the highest-priority unfinished task for the briefing.

The node prepares structured information for the subsequent stages.

---

## 6. AI-Powered Email Summarization

The Email Summarizer node uses Google Gemini to summarize the filtered email information.

![AI Summary Generation LLM Node](07-AI-Summary-Generation-LLM-Node.png)

The summarization instructions are designed to:

- Generate one bullet point for each email.
- Preserve the original email subject.
- Use the available email snippet.
- Avoid inventing unsupported information.
- Avoid combining or splitting separate emails.
- Avoid duplicate summaries.
- Indicate when an email snippet is incomplete.
- Return a suitable message when no important emails are found.

**Note:** The AI summarizer receives the email subject and snippet, not the complete email body.

---

## 7. Build Summary — JavaScript Code Node

The Build Summary node converts the processed information into the final structured briefing.

![Build Daily Briefing Summary Code Node](08-Build-Daily-Briefing-Summary-Code-Node.png)

It organizes the information into the following sections:

| Section | Content |
|---|---|
| Today's Calendar | Events scheduled for today |
| Upcoming Events | Future calendar events |
| Important Emails | AI-generated email summaries |
| Overdue Tasks | Unfinished overdue tasks |
| Due Today | Unfinished tasks due today |
| Due Tomorrow | Unfinished tasks due tomorrow |
| Upcoming Tasks | Other unfinished tasks with future deadlines |
| Top Priority | Highest-priority unfinished task |

This node makes the collected information easier to read and act upon by arranging it into a consistent briefing format.

---

## 8. Final Output and Email Delivery

The Send Summary node delivers the generated briefing through Gmail.

### What Does the Final Briefing Contain?

The final email provides a consolidated overview of:

- Daily calendar events
- Upcoming events
- Important emails
- Overdue tasks
- Pending tasks and deadlines
- Highest-priority unfinished task
- Task statistics

### Example of the Final Output

The final briefing email is displayed in three parts below.

![Daily Briefing Email - Part 1](03-Daily-Briefing-Email-Notification-Part-1.png)
![Daily Briefing Email - Part 2](04-Daily-Briefing-Email-Notification-Part-2.png)
![Daily Briefing Email - Part 3](05-Daily-Briefing-Email-Notification-Part-3.png)

The purpose is to provide the user with important daily information in one email instead of manually checking multiple applications.

---

## 9. Successful Workflow Execution

The following screenshot demonstrates a successful workflow execution.

![Successful Workflow Execution](02-Successful-Workflow-Execution.png)

---

## 10. Error-Notification Workflow

A separate workflow is provided for error notifications.

Its basic structure is:

**Error Trigger → Send Error Notification**

The workflow is designed to send an email notification when an associated workflow execution fails.

### Error Notification Example

![Error Notification Email](06-Error-Notification-Email.png)

### How to Configure It

1. Import the error-notification JSON file into n8n.
2. Configure its Gmail credentials.
3. Set the notification recipient.
4. Save and activate the error workflow.
5. Open the main workflow settings.
6. Select the imported error workflow as the error workflow.
7. Save the main workflow.

**Important:** Importing the error workflow does not automatically associate it with the main workflow. This must be configured separately.

---

## 11. Repository Contents

The repository contains the following 13 project files:

| File | Description |
|---|---|
| `01-Daily-Briefing-Workflow-Overview.png` | Main workflow architecture |
| `02-Successful-Workflow-Execution.png` | Successful execution screenshot |
| `03-Daily-Briefing-Email-Notification-Part-1.png` | Briefing email — Part 1 |
| `04-Daily-Briefing-Email-Notification-Part-2.png` | Briefing email — Part 2 |
| `05-Daily-Briefing-Email-Notification-Part-3.png` | Briefing email — Part 3 |
| `06-Error-Notification-Email.png` | Error notification email |
| `07-AI-Summary-Generation-LLM-Node.png` | AI summarization configuration |
| `08-Build-Daily-Briefing-Summary-Code-Node.png` | JavaScript summary generation |
| `09-Fetch-Tasks-from-Google-Sheets.png` | Google Sheets integration |
| `10-Daily AI Briefing Automation Technical Documentation.pdf` | Technical documentation |
| `11-AI Daily Briefing - Demonstration & Execution.mp4` | Demonstration video |
| `12-Daily-AI-Briefing-Workflow-Sanitized.json` | Main workflow JSON |
| `13-Main-Automations-Error-Workflow-Sanitized.json` | Error-notification workflow JSON |

### Why Are Sample Input Files Not Included?

This automation does not depend on separate CSV or JSON input files.

It retrieves live data directly from connected Google services:

- Google Calendar
- Gmail
- Google Sheets

These services contain account-specific information, including personal emails, calendar events, and task records.

For privacy and security reasons, sample input files containing personal or account-specific information are not included.

**How can someone test the workflow without sample files?**

Users can create their own test records directly in Google Sheets, Google Calendar, and Gmail after connecting their accounts.

No separate sample CSV file is required.

---

## 12. Workflow JSON Files

The complete n8n workflows are available in this repository as sanitized JSON files. You can download them and import them directly into your n8n instance.

| Workflow | Description | File |
|---|---|---|
| Main Workflow | Collects calendar events, important emails, and tasks, processes the data, generates an AI-powered briefing, and delivers it through Gmail. | [Download Main Workflow JSON](12-Daily-AI-Briefing-Workflow-Sanitized.json) |
| Error Workflow | Handles workflow execution errors and sends error notification emails through Gmail. | [Download Error Workflow JSON](13-Main-Automations-Error-Workflow-Sanitized.json) |

**Important Notes:**
- These JSON files are sanitized workflow templates. Your personal credentials and configuration details are not included.
- After importing, configure your own Google Calendar, Gmail, Google Sheets, and Google Gemini credentials.
- Update the required configuration values, including the Google Sheets document and email recipient.
- The Error Workflow must be configured and associated with the Main Workflow in n8n to enable error notifications.

---

## 13. Setup and Configuration

Follow these instructions to reproduce the automation in your own n8n environment.

### Prerequisites

Before starting, you need:

- An n8n instance.
- A Google account with access to Gmail, Google Calendar, and Google Sheets.
- Access to the Google Gemini API.
- A Google Spreadsheet with the required task columns.

### Step 1 — Import the Main Workflow

1. Download `12-Daily-AI-Briefing-Workflow-Sanitized.json` from the repository.
2. Open n8n.
3. Navigate to the workflows section.
4. Choose Import from File.
5. Select the downloaded JSON file.
6. Open the workflow and review its nodes.

Do not activate it yet.

### Step 2 — Configure Google Calendar Credentials

1. Open the Get Events node.
2. Select or create Google Calendar OAuth2 credentials.
3. Connect your Google account.
4. Grant the required permissions.
5. Select your primary calendar.

### Step 3 — Configure Gmail Credentials

1. Open the Get Emails node.
2. Configure your Gmail OAuth2 credentials.
3. Connect your Google account.
4. Grant the required permissions.

Also open the Send Summary node and configure the Gmail credential used for sending the briefing.

### Step 4 — Create and Configure Google Sheets

Create a Google Spreadsheet with these exact column headings:

| Task | Due Date | Priority | Status |
|---|---|---|---|
| Complete project documentation | YYYY-MM-DD | High | Pending |
| Review upcoming deadlines | YYYY-MM-DD | Medium | In Progress |
| Prepare weekly report | YYYY-MM-DD | Low | Done |

The records above are fictional examples for testing. Replace the dates with suitable test dates.

Now:

1. Open the Fetch Tasks node.
2. Configure your Google Sheets OAuth2 credentials.
3. Replace the spreadsheet ID placeholder:

`REPLACE_WITH_YOUR_SHEET_ID`

4. Select the correct spreadsheet and sheet.
5. Confirm the column mappings.

**Data requirements:**

- Use the exact column names.
- Use consistent date formatting.
- Use High, Medium, or Low for priority.
- Use Pending, In Progress, or Done for status.
- Use the exact `Done` status for completed tasks.

### Step 5 — Configure Google Gemini

1. Obtain access to the Gemini API.
2. Create an API key through Google AI Studio.
3. Open the Google Gemini Chat Model node.
4. Configure your Gemini API credential in n8n.
5. Select a supported Gemini model.
6. Save the configuration.

Never publish your API key or include it in the repository.

### Step 6 — Configure Email Delivery

1. Open the Send Summary node.
2. Configure your Gmail credentials.
3. Replace the recipient placeholder:

`your-email@example.com`

4. Enter the email address where you want to receive the briefing.
5. Review the email subject and HTML content.

### Step 7 — Verify Schedule and Timezone

The workflow is configured for:

- Time: 8:45 AM
- Timezone: Asia/Karachi

Check the Schedule Trigger and workflow timezone settings before activation.

### Step 8 — Import and Configure the Error Workflow

1. Download `13-Main-Automations-Error-Workflow-Sanitized.json`.
2. Import it into n8n.
3. Configure its Gmail credentials.
4. Set the recipient email address.
5. Save and activate the error workflow.
6. Open the main workflow settings.
7. Select the imported error workflow as the error workflow.
8. Save the main workflow.

### Step 9 — Test the Automation

Before enabling automatic execution, run the main workflow manually.

**Google Sheets testing:**

Create tasks with different:

- Due dates
- Priority levels
- Statuses

Include overdue, due-today, due-tomorrow, upcoming, and completed tasks.

**Google Calendar testing:**

Create events for today and future dates.

**Gmail testing:**

Send or receive emails with subjects containing:

- Internship
- Scholarship
- Loan
- Financial Aid

Also include unrelated email subjects to verify the filtering logic.

**Execute and review:**

1. Execute the main workflow manually.
2. Review the execution data.
3. Check the Prepare Briefing output.
4. Review the Email Summarizer output.
5. Check the Build Summary output.
6. Open Gmail and inspect the final briefing.

### Step 10 — Activate the Automation

Once the configuration and manual execution have been verified:

1. Save the main workflow.
2. Confirm all required credentials are connected.
3. Confirm the error workflow is associated.
4. Activate the main workflow.
5. Monitor the next scheduled execution.

---

## 14. Testing Scenarios

The following scenarios can be used to validate the workflow.

| Scenario | Expected Behaviour |
|---|---|
| Email subject contains Internship | Passes the email filter |
| Email subject contains Scholarship | Passes the email filter |
| Unrelated email subject | Excluded by the filter |
| Task deadline has passed | Categorized as overdue if unfinished |
| Task deadline is today | Appears under due today if unfinished |
| Task deadline is tomorrow | Appears under due tomorrow if unfinished |
| Task status is Done | Treated as completed |
| Task priority is High | Receives the highest priority ranking |
| Calendar event is today | Appears in today's calendar section |
| Calendar event is in the future | Appears in upcoming events |

For error-notification testing, perform a controlled failure after configuring and associating the error workflow. Verify that the configured recipient receives the notification.

---

## 15. Limitations and Considerations

- **Email Filtering:** The filter checks email subjects only. Relevant emails without matching keywords may be missed.
- **Email Summarization:** The AI summarizer receives email subjects and snippets, not complete email bodies.
- **Calendar Retrieval:** The current configuration retrieves up to 7 events within its configured time window.
- **Gmail Retrieval:** The current configuration retrieves up to 10 emails.
- **Task Structure:** The Google Sheet must contain the expected columns.
- **Priority Logic:** The predefined ranking is High, Medium, and Low.
- **AI Accuracy:** Generated summaries should be reviewed when accuracy is important.
- **Credentials:** Users must configure their own Google and Gemini credentials.
- **Error Notifications:** The separate error workflow requires manual association with the main workflow.
- **WhatsApp:** WhatsApp delivery is not implemented in the current workflow.

---

## 16. Privacy and Security

This project works with user-authorized Google accounts.

For safe use:

- Never upload API keys or OAuth credentials.
- Do not publish personal emails or calendar records.
- Use fictional or non-sensitive data for testing.
- Review screenshots and recordings before publishing.
- Keep original workflow exports containing personal identifiers private.
- Use your own Google and Gemini credentials.

The workflow JSON files in this repository should be sanitized before publication.

---

## 17. Future Improvements

Potential future enhancements include:

- More email classification categories.
- Improved AI-based email prioritization.
- Integration with additional task management platforms.
- WhatsApp or Telegram briefing delivery.
- More advanced task prioritization.
- Improved error monitoring.
- Customizable briefing schedules.

These are potential improvements and are not claimed as implemented features.

---

## 18. Technical Documentation

For more detailed technical information, configuration notes, and implementation details, refer to:

[**Daily AI Briefing Automation Technical Documentation (PDF)**](10-Daily%20AI%20Briefing%20Automation%20Technical%20Documentation.pdf)

---

## 19. Author

**Safi UR Rehman**

Management Sciences Student at GIKI | AI & Workflow Automation

GitHub: [SafiKhan934](https://github.com/SafiKhan934)

---

## Acknowledgement

This project was developed to explore practical applications of AI and workflow automation in everyday business processes.

It demonstrates how multiple business applications can be integrated to reduce repetitive manual work and make important information more accessible.

If you find this project useful, feel free to explore the workflows and adapt the automation to your own requirements.
