# AI Bootcamp Automated Email Sender 📧

Automated email system for sending AI Bootcamp registration confirmation emails to participants.

## 🎯 Overview

This system automatically sends personalized HTML emails to AI Bootcamp participants with:
- Welcome message with participant's name
- Bootcamp details (date, time, topics)
- WhatsApp group join link
- Professional email template

## 🚀 Features

### ✨ Email Template
- Beautiful responsive HTML design
- Personalized with participant names
- WhatsApp group integration
- Mobile-friendly layout
- Professional branding

### 📊 Smart Rate Limiting
- 30-second delays between emails
- Safe sending rates to prevent Gmail blocking
- Progress tracking with real-time updates

### 🔧 CSV Data Management
- Load participants from CSV file
- Automatic duplicate detection
- Clean data handling

## 📋 Prerequisites

1. **Python 3.7+** installed
2. **Gmail account** with App Password enabled
3. **Participants CSV file** with name and email

### Gmail Setup
1. Enable 2-Factor Authentication on your Gmail account
2. Generate an App Password:
   - Go to Google Account settings
   - Security → 2-Step Verification → App passwords
   - Generate password for "Mail"
3. Update credentials in `.env` file

## 📁 Project Structure

```
AutomatedMailSender/
├── GPTechBootcamp.py        # Main email sender script
├── test_email.py            # Simple test script
├── README.md                # Documentation
├── .env                     # Environment configuration
├── env.example              # Example environment file
├── requirements.txt         # Python dependencies
└── data/
    └── participants.csv     # Participant data (161 entries)
```

## ⚙️ Configuration

### 1. Create .env file
```bash
cp env.example .env
```

### 2. Update .env with your details
```bash
SENDER_EMAIL=your_email@gmail.com
SENDER_PASSWORD=your_16_digit_app_password
EVENT_NAME=AI Bootcamp
PARTICIPANTS_FILE=data/participants.csv
DELAY_BETWEEN_EMAILS=30
ORGANIZATION_NAME=GP Tech Global Academy
```

### 3. Prepare participants.csv
```csv
name,email
Participant Name,email@example.com
```

## 🚀 Usage

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Send Emails
```bash
python3 GPTechBootcamp.py
```

### Test Email (Single)
```bash
python3 test_email.py
```

## 📧 Email Details

### Subject
```
⏰ Just 22 Hours Left - AI Bootcamp | GP Tech Global Academy
```

### Content Includes
- Personalized greeting with participant name
- Urgent reminder: "Just 22 hrs left!"
- WhatsApp group join button
- Bootcamp details:
  - **Date**: Sunday, 29 March 2026
  - **Time**: 10:00 AM to 12:30 PM
  - **Topics**: AI/ML, Prompt Engineering, Generative AI, Agentic AI
- Signature: Saurav Singh, Founder & CEO

### WhatsApp Group
https://chat.whatsapp.com/H36GU4Wbene84cJ8Fcj6Jw

## ⏱️ Timing & Performance

### Estimated Execution Time
- **161 participants** × 30 seconds = ~80 minutes (1 hour 20 minutes)
- Safe and within Gmail limits

### Gmail Rate Limits
- **Daily Limit**: 500 emails (Free Gmail)
- **Our Rate**: 2 emails per minute (very safe)
- **Total to send**: 161 emails ✅

## 🛡️ Safety Features

- Conservative 30-second delays
- Unique Message-ID for each email
- Timestamp-based uniqueness
- Error handling and logging
- Progress tracking

## 🔧 Troubleshooting

### Email Not Received?
1. Check spam/junk folder
2. Check Promotions tab (Gmail)
3. Search for "GP Tech" in All Mail
4. Verify App Password is correct
5. Try with different Gmail account

### Authentication Error?
- Ensure 2FA is enabled
- Generate new App Password
- Use App Password, not regular password

### Duplicate Detection?
- Code uses unique Message-ID
- Each email has timestamp
- Should not have duplicate issues

## 📊 Current Data

- **Total Participants**: 161
- **Duplicates Removed**: Yes
- **Data Source**: data/participants.csv
- **Ready to Send**: ✅

## 👨‍💼 Event Details

**Event**: AI Bootcamp  
**Organizer**: GP Tech Global Academy  
**Founder & CEO**: Saurav Singh  
**Date**: Sunday, 29 March 2026  
**Time**: 10:00 AM - 12:30 PM  

## 🎯 Topics Covered

- AI/ML Fundamentals
- Prompt Engineering
- Generative AI
- Agentic AI

---

## � License

Created for AI Bootcamp by GP Tech Global Academy.

## 🚀 Ready to Send!

Your automated email system is configured and ready to send 161 professional registration emails!

**Run**: `python3 GPTechBootcamp.py`  
**Time**: ~80 minutes  
**Success Rate**: Expected 100% 🎉


---

## 👨‍💻 Developer

**Developed by**: Adarsh Sharma  
**For**: GP Tech Global Academy  
**Purpose**: AI Bootcamp 2026 Registration System

---

*Made with ❤️ by Adarsh Sharma*
