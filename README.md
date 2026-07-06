# AI Nutrition Tracker with Webhook, OpenAI, Google Sheets & Slack Alerts

This workflow is an AI-powered nutrition and fitness tracking system built in **n8n**. It receives user input via webhook, analyzes food or activity using AI, updates daily calorie and protein intake in Google Sheets and sends alerts via Slack when limits or risks are detected. It also resets daily metrics automatically using a scheduled trigger.

### Quick Start Guide (Fast Implementation)

1. Connect your **Google Sheets** account with the required columns.
2. Configure **OpenAI API** credentials.
3. Set up **Slack** integration for alerts.
4. Deploy the **Webhook** node for receiving user input.
5. Enable the **Schedule Trigger** for daily reset.
6. Test by sending a sample message (food/activity) to the webhook.

## What It Does

This workflow automates real-time nutrition tracking by processing user input such as food consumption or physical activities. When a user sends a message through a webhook, the system fetches their profile data from Google Sheets and validates their existence before continuing.

The input is then analyzed using an **AI model** that classifies it as food or activity. Based on this classification, it estimates calories, protein intake, calories burned and identifies potential health risks. The processed data is combined with existing user metrics to maintain an updated daily summary.

Additionally, the workflow monitors calorie thresholds and risk patterns. If a user exceeds their daily calorie target or shows unhealthy behavior patterns, alerts are sent to **Slack**. A scheduled process resets all users' daily metrics, ensuring accurate tracking for each new day.

## Who's It For

- Fitness app developers
- Health and wellness platforms
- Personal trainers and nutritionists
- Automation engineers building health tracking systems
- Businesses managing user diet and activity tracking

## Requirements

To use this workflow, you need:

- [**n8n account (Self-hosted or Cloud)**](https://n8n.partnerlinks.io/om1efg2qgvwi)
- Google Sheets account with a structured sheet
- OpenAI API credentials
- Slack workspace with API access
- Basic understanding of webhook usage

### Required Google Sheets Columns

- `Name`
- `Phone` (used as unique identifier)
- `Goal`
- `Daily_Calorie_Target`
- `Consumed_Calories`
- `Protein`
- `Last_Meal`
- `Status`
- `Risk_Count`

## How It Works & Setup Guide

### Step 1: Configure Webhook

**Node:** Receive User Input

- Set webhook path (e.g. `/diet-input`)
- This endpoint receives user messages (food/activity input).

### Step 2: Connect Google Sheets

**Node:** Fetch User Data

- Map the `Phone` column with incoming webhook data (`body.phone`)
- Ensure the correct **Sheet ID** and **Sheet Name** are configured.

### Step 3: Validate User

**Node:** Validate User Exists

- Ensures only valid users are processed.

### Step 4: Configure AI Analysis

**Node:** AI Nutrition Analyzer

Uses OpenAI to:

- Detect input type (**FOOD** / **ACTIVITY**)
- Estimate calories and protein
- Detect health risks
- Generate personalized suggestions and replies

**Node:** AI Model (GPT)

- Ensure OpenAI credentials are connected properly.

### Step 5: Process Data

**Node:** Process Nutrition Data

Updates:

- Total calories
- Protein intake
- Risk count

Handles both food intake and activity adjustments.

### Step 6: Monitor Thresholds

**Node:** Check Calorie Threshold

- Sends a Slack alert if the daily calorie limit is exceeded.

### Step 7: Risk Detection

**Node:** Check Health Risk

- Sends an alert whenever a health risk is detected.

**Node:** Check Critical Risk

- Sends a critical alert when the risk count is **3 or higher**.

### Step 8: Respond to User

**Node:** Send API Response

Returns:

- AI-generated reply
- Calories consumed
- Updated daily total

### Step 9: Update User Data

**Node:** Update User Data

- Writes updated metrics back to Google Sheets.

### Step 10: Daily Reset Automation

**Node:** Daily Reset Trigger

**Node:** Fetch All Users → Reset Daily Stats

Resets:

- Calories = 0
- Protein = 0
- Risk Count = 0
- Status = `NEW_DAY`

## How To Customize Nodes

- **AI Nutrition Analyzer:** Modify calorie logic, risk definitions or add new dietary rules.
- **Calorie Threshold:** Change comparison logic based on different fitness goals.
- **Slack Messages:** Customize alert messages and formatting.
- **Google Sheets Mapping:** Add more fields such as carbs, fats or water intake.
- **Webhook Input Structure:** Adjust the input format for mobile apps, chatbots or other integrations.

## Add-ons (Enhancements)

- Add **WhatsApp** or **SMS** notifications for user alerts.
- Integrate with mobile apps for real-time tracking.
- Add meal history logging.
- Include weekly or monthly analytics dashboards.
- Add AI meal recommendations based on user goals.
- Integrate wearable device data (steps, workouts).

## Use Case Examples

- Fitness app backend for automatic diet and activity tracking.
- Personal trainer dashboard to monitor client calorie intake and health risks.
- Corporate wellness programs tracking employee health metrics.
- Diet coaching automation with AI-powered recommendations.
- Health monitoring systems that detect unhealthy behavior patterns and trigger alerts.

## Troubleshooting Guide

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| Webhook not receiving data | Incorrect webhook URL | Verify webhook path and request method |
| User not found | Phone mismatch in Google Sheets | Ensure phone format matches incoming data |
| AI response parsing fails | Invalid JSON from AI | Update the prompt to enforce strict JSON output |
| Slack alerts not sent | Incorrect Slack credentials | Reconnect Slack API credentials |
| Data not updating in Google Sheets | Column mapping issue | Verify the `Phone` column mapping |
| Calories not updating | Parsing or logic issue | Review calculation logic in the Code node |
| Daily reset not working | Schedule Trigger misconfigured | Verify trigger schedule and interval |

## Need Help?

If you need help customizing this workflow, integrating it with your health and fitness ecosystem, or extending it with AI-powered nutrition insights, wearable device integrations, meal planning, and advanced analytics, our **WeblineIndia** team is ready to assist.

Explore our **[Process Automation Solutions](https://www.weblineindia.com/process-automation-solutions.html)** or connect with our **[n8n workflow development experts](https://www.weblineindia.com/n8n-automation/)** to build, customize, and scale your business automation with confidence.
