# Brightmate WhatsApp Bot with Google Sheets

## Features:
- Collects student name and class
- Stores data in Google Sheets
- Sends brochure and counselling link
- Works with WhatsApp via Twilio

## Setup Instructions:

1. Create a Google Sheet named "Brightmate Leads"
2. Share the sheet with your Google Service Account
3. Save the service account JSON key as `service_account.json` in the project folder
4. Install requirements and run:
   ```
   pip install -r requirements.txt
   python app.py
   ```
5. Use ngrok or Render to expose the bot
