# Smart Meeting Scheduler

An AI-powered meeting scheduling automation built using **n8n**, **Telegram**, **Google Gemini**, **Google Calendar**, and **Gmail**.

## Features

- Accepts meeting requests through Telegram.
- Uses Google Gemini to understand meeting details.
- Processes meeting information using a Python code node.
- Automatically creates Google Calendar events.
- Generates Google Meet links.
- Sends meeting confirmations through Gmail and Telegram.

## Workflow

Telegram → AI Agent → Python Processing → Condition Check → Google Calendar → Gmail / Telegram

## Technologies Used

- n8n
- Google Gemini API
- Telegram Bot API
- Google Calendar API
- Gmail API
- Python

## Screenshots

### 1. Complete Workflow Overview
![Workflow Overview](screenshots/workflow_overview.png)

### 2. Telegram Meeting Request
![Telegram Meeting Request](screenshots/telegram_meeting_request.jpeg)

### 3. Successful Workflow Execution
![Successful Execution](screenshots/successful_workflow_execution.png)

### 4. Invalid Meeting Request
![Invalid Meeting Request](screenshots/invalid_meeting_request.jpeg)

### 5. Invalid Request Execution
![Invalid Request Execution](screenshots/invalid_request_execution.png)

### 6. Meeting Confirmation Email
![Meeting Confirmation Email](screenshots/meeting_confirmation_email.jpeg)

## Project Structure

```text
Smart-Meeting-Scheduler/
├── workflow/
│   └── meeting_scheduler.json
├── screenshots/
└── README.md
```

## Disclaimer

This project is developed for learning and automation purposes. Credentials and API keys are not included in this repository.