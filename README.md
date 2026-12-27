# 🤖 AI LinkedIn Post Generator Automation

An AI-powered LinkedIn content automation workflow built using **n8n** and **Google Gemini AI**.

This automation creates, improves, formats, and publishes LinkedIn posts automatically. It uses AI to generate professional content, create hashtags, attach images, publish on LinkedIn, and update the content tracking sheet.

---

## 🚀 Overview

Creating consistent LinkedIn content manually takes time.

This project automates the complete content creation and publishing process by combining AI and workflow automation.

The system takes daily topics from a Google Sheets content calendar, generates a LinkedIn post using Gemini AI, optimizes the content, and publishes it automatically.

---

## ✨ Features

- ✅ Automated daily LinkedIn posting
- ✅ AI-generated LinkedIn content
- ✅ AI-powered content improvement
- ✅ Automatic hashtag generation
- ✅ Mobile-friendly post formatting
- ✅ Image attachment automation
- ✅ LinkedIn API integration
- ✅ Google Sheets content calendar integration
- ✅ Automatic posting status update

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini AI | Content generation and optimization |
| LinkedIn API | Automatic post publishing |
| Google Sheets | Content calendar management |
| Google Drive | Image storage and retrieval |

---

## 🔄 Workflow Architecture

```
Daily Schedule Trigger
↓
Google Sheets Content Calendar
↓
Filter Today's Topic
↓
Generate LinkedIn Post (Gemini AI)
↓
Review & Improve Caption
↓
Generate LinkedIn Hashtags
↓
Format Final LinkedIn Post
↓
Download Image from Google Drive
↓
Publish Post on LinkedIn
↓
Update Content Status in Google Sheets
```

---

## ⚙️ How It Works

### 1. Content Calendar

Topics are managed through Google Sheets.

The sheet contains:

- Date
- Topic
- Image URL
- Posting Status

The automation checks the current date and selects the scheduled topic.

---

### 2. AI Post Generation

Google Gemini AI generates a LinkedIn post based on the selected topic.

The AI creates:

- Strong opening hook
- Professional content
- Practical insights
- Engagement question

---

### 3. AI Content Improvement

The generated post is reviewed and improved using AI.

The improvement process focuses on:

- Better readability
- Natural human tone
- Clear messaging
- Removing unnecessary words

---

### 4. Hashtag Generation

AI creates relevant LinkedIn hashtags based on the post topic and target audience.

---

### 5. Automatic Publishing

The final post and image are automatically published on LinkedIn using LinkedIn API integration.

After publishing, the Google Sheet status is updated automatically.

---

## 🎯 Use Cases

- Personal branding automation
- LinkedIn content management
- AI social media workflows
- Creator productivity automation
- Professional content scheduling

---

## 🔮 Future Improvements

- AI-powered trending topic research
- Automatic monthly content planning
- LinkedIn performance analytics
- Engagement tracking
- Multi-platform content publishing

---

## 📸 Workflow Preview

(Add your n8n workflow screenshot here)

---

## 👨‍💻 Author

**Vineet Shukla**

Aspiring Data Analyst | AI Automation Enthusiast

LinkedIn:
https://www.linkedin.com/in/vineetshukla1206

---

## ⭐ Project Goal

The goal of this project is to demonstrate how AI and automation can reduce repetitive tasks and create a complete automated content publishing system.
