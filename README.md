# 🤖 AI LinkedIn Post Generator Automation

An AI-powered LinkedIn content automation workflow built using **n8n, Google Gemini AI, LinkedIn API, and Google Sheets**.

This automation creates, improves, formats, and publishes LinkedIn posts automatically. It uses AI to generate professional content, create hashtags, attach images, publish posts on LinkedIn, and update content tracking status.

---

## 🚀 Overview

Creating consistent LinkedIn content manually requires time and effort.

This project automates the complete LinkedIn content creation and publishing process by combining **AI + Workflow Automation**.

The system:

- Takes daily topics from a Google Sheets content calendar
- Generates LinkedIn posts using Google Gemini AI
- Improves content quality and readability
- Generates relevant hashtags
- Formats posts for LinkedIn
- Adds images automatically
- Publishes posts through LinkedIn API
- Updates posting status automatically

---

# ✨ Features

✅ Automated daily LinkedIn posting  
✅ AI-generated LinkedIn content  
✅ AI-powered content improvement  
✅ Automatic hashtag generation  
✅ Mobile-friendly post formatting  
✅ Image attachment automation  
✅ LinkedIn API integration  
✅ Google Sheets content calendar integration  
✅ Automatic posting status update  

---

# 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini AI | Content generation and optimization |
| LinkedIn API | Automatic post publishing |
| Google Sheets | Content calendar management |
| Google Drive | Image storage and retrieval |

---

# 🔄 Workflow Architecture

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

# ⚙️ How It Works

## 1. Content Calendar

Topics are managed through Google Sheets.

The content calendar contains:

- Date
- Topic
- Image URL
- Posting Status

The automation checks the current date and selects the scheduled topic.

---

## 2. AI Post Generation

Google Gemini AI generates LinkedIn posts based on the selected topic.

The AI creates:

- Strong opening hook
- Professional content
- Practical insights
- Engagement question

---

## 3. AI Content Improvement

The generated post is improved using AI.

The improvement process focuses on:

- Better readability
- Natural human tone
- Clear messaging
- Removing unnecessary words

---

## 4. Hashtag Generation

AI generates relevant LinkedIn hashtags based on:

- Post topic
- Target audience
- Industry relevance

---

## 5. Automatic Publishing

The final post with image is automatically published on LinkedIn using LinkedIn API integration.

After publishing, the Google Sheet status is updated automatically.

---

# 📸 Workflow Preview

## n8n Workflow

![Workflow Preview](screenshots/workflow.png)


## LinkedIn Post Output

![LinkedIn Post](screenshots/linkedin-post.png)

---

# 📁 Project Structure

```
AI-LinkedIn-Post-Generator-Automation
│
├── workflow
│   └── AI-LinkedIn-Post-Generator.json
│
├── screenshots
│   ├── workflow.png
│   └── linkedin-post.png
│
├── .gitignore
│
└── README.md
```

---

# 🎯 Use Cases

- Personal branding automation
- LinkedIn content management
- AI social media workflows
- Creator productivity automation
- Professional content scheduling

---

# 🔮 Future Improvements

- AI-powered trending topic research
- Automatic monthly content planning
- LinkedIn performance analytics
- Engagement tracking
- Multi-platform content publishing

---

# 👨‍💻 Author

**Vineet Shukla**

Aspiring Data Analyst | AI Automation Enthusiast

LinkedIn:  
https://www.linkedin.com/in/vineetshukla1206

---

# ⭐ Project Goal

The goal of this project is to demonstrate how AI and automation can reduce repetitive tasks and create a complete automated content publishing system.
