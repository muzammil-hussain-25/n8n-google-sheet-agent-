n8n Google Sheet Agent Automation

This workflow automatically connects Gmail → Google Sheets → Reporting → Alerts inside n8n.
It helps you save time, avoid manual data entry, and build agent-based automations easily.

🚀 What This Workflow Does

Fetches emails from Gmail (auto-checks inbox)

Extracts important information
(name, email, report data, order info, etc.)

Adds/Updates rows in Google Sheets

Processes the data
(cleaning, formatting, filtering…)

Sends notifications to your Discord / sales team / internal channel

Runs automatically on schedule or on each new email

🧩 Nodes Used

Gmail Trigger / Gmail Node

HTTP Node (optional data fetching)

Google Sheets Node

Function Node (formatting data)

IF Node (filtering)

Discord / Telegram / Slack Node

Set Node (cleaning + structuring fields)

📁 Use Case Example

This automation is useful if:

You receive customer orders via Gmail

You store reports or lead data in Google Sheets

Your team needs instant updates

You want a simple agent workflow for freelancing portfolio

You want to show real-world automation skills using n8n

🛠️ How to Use This Workflow

Clone this repo

Import the .json workflow file into n8n

Add your credentials:

Gmail API

Google Sheets API

Webhook / Discord token

Run once to test

Activate the workflow for automation
