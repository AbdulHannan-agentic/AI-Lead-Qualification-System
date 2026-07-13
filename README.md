# 🚀 AI Lead Qualification System
https://ai-lead-qualification.netlify.app/
An AI-powered Lead Qualification System built using **n8n**, **Google Gemini**, **Gmail API**, and a responsive **HTML Landing Page**.

The system automatically analyzes incoming leads, scores them, classifies them as **Hot**, **Warm**, or **Cold**, and sends personalized follow-up emails.

---

# ✨ Features

- 🤖 AI Lead Qualification
- 📊 Lead Score (0-100)
- 🔥 Hot / 🟡 Warm / ❄️ Cold Classification
- 📧 Personalized Email Generation
- ⚡ Automatic Gmail Response
- 🌐 Responsive HTML Landing Page
- 🔗 Webhook Integration
- 🧠 Google Gemini AI
- 🔄 End-to-End n8n Automation

---

# 🛠 Tech Stack

- HTML5
- CSS3
- JavaScript
- n8n
- Google Gemini
- Gmail API
- Webhook

---

# 📊 Workflow

HTML Landing Page

↓

Webhook

↓

Edit Fields

↓

Google Gemini

↓

Code (Parse JSON)

↓

Switch (Hot / Warm / Cold)

↓

Gmail Auto Reply

---

# 📂 Project Structure

```
AI-Lead-Qualification-System
│
├── workflow.json
├── index.html
├── README.md
│
└── images
    ├── workflow-diagram.png
    ├── landing-page.png
    └── workflow.png
```

---

# 📸 Workflow Diagram

> Add your workflow diagram here.

---

# 🚀 How It Works

1. User submits the lead form.
2. Data is sent to an n8n Webhook.
3. Gemini AI analyzes the lead.
4. AI assigns:
   - Lead Score
   - Lead Quality
   - Priority
   - Deal Size
5. Switch routes the lead.
6. Gmail sends a personalized email automatically.

---

# 🎯 Future Improvements

- CRM Integration
- Google Sheets Database
- Slack Notifications
- Discord Notifications
- PDF Report Generation
- Dashboard
- Multi-language Support

---

# 👨‍💻 Author

Abdul Hannan

---

# 📄 License

MIT License
