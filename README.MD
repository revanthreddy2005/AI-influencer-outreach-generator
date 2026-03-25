# 🚀 AI Influencer Outreach Generator

An AI-powered workflow built using n8n that analyzes influencer profiles and generates personalized LinkedIn outreach messages using Large Language Models (LLMs).

---

## 🔍 Features

* Automated influencer profile analysis
* Identifies audience type, niche, and engagement quality
* Generates personalized LinkedIn outreach messages
* Multi-step LLM pipeline for improved contextual accuracy

---

## ⚙️ Tech Stack

* n8n (Workflow Automation)
* OpenRouter API (LLM Integration)
* GPT-based Models
* JavaScript (Data Transformation in n8n)

---

## 🧠 Workflow Overview

This project uses a **multi-step AI pipeline** instead of a single API call:

1. User inputs an influencer profile
2. First LLM analyzes:

   * Audience type
   * Content niche
   * Engagement quality
3. Second LLM generates a personalized outreach message
4. Output is cleaned and formatted for real-world use

---

## 📸 Workflow Preview

![Workflow](screenshots/workflow.png)

---

## 📊 Example

### Input:

Tech influencer sharing AI tools, productivity hacks, and startup insights. 50k followers, moderate engagement.

### Output:

Hi [Influencer's Name],

I recently came across your profile and was really impressed by your work in AI tools and productivity. Your insights are incredibly valuable, and your ability to connect with your audience stands out.

I would love to connect and explore potential opportunities for collaboration. Looking forward to learning more from your work.

Best regards,
[Your Name]

---

## 💡 Use Cases

* Influencer marketing automation
* Personalized outreach generation
* Networking for professionals and founders
* Lead generation workflows

---

## 📂 Project Structure

* `workflow.json` → n8n workflow export
* `screenshots/` → Workflow and output images
* `README.md` → Project documentation

---

## 🚀 Future Improvements

* Add influencer scoring system
* Integrate frontend interface
* Expand to multi-platform outreach (Email, Twitter, etc.)

---

## 👤 Author

**Revanth Reddy Bommala**
AI & Data Science Student

📧 [saireddybommala2005@gmail.com]

