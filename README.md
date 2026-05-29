## Birthday Email Automation

Automated birthday email sender built with Python.
Checks if today matches any birthday in a CSV file and sends a personalized email automatically.

## How it works
1. Reads birthdays from a CSV file
2. Checks if today's date matches any birthday
3. Picks a random letter template
4. Replaces the placeholder with the person's name
5. Sends the email automatically via Gmail

## Features
- Automated daily birthday detection using datetime
- Personalized emails from customizable letter templates
- Data management with Pandas
- Gmail integration with smtplib

## Setup
1. Install dependencies:
   pip install pandas
2. Add your Gmail credentials in main.py:
   MY_EMAIL = "your_email@gmail.com"
   MY_PASSWORD = "your_app_password"
3. Enable 2-step verification on Gmail and generate an App Password
4. Add birthdays to birthdays.csv
5. Run main.py daily or schedule it with a task scheduler

## Tech used
- Python
- Pandas
- smtplib
- datetime
