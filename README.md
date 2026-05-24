# 🎬 YouTube Script AI Agent — n8n Workflow

An AI-powered n8n workflow that turns any topic into a complete, ready-to-upload YouTube script in seconds.

## 🛠️ Built With
- **n8n** (Self-Hosted) — workflow automation
- **Google Gemini** — AI script writing
- **SearchAPI** — real-time Google research
- **Simple Memory** — conversation context

## ✨ What It Does
Type a topic in chat → the agent searches Google for latest facts → Gemini writes a full script with a viral hook, structured sections, and CTA → saves as a `.txt` file to your PC.

## 🚀 Quick Start
1. Import workflow JSON into n8n
2. Add your **Gemini** and **SearchAPI** credentials
3. Set Query field in SearchAPI node to:
```
{{ $fromAI("query", "search query", "string") }}
```
4. Click **Open Chat** and type your topic

## 💬 Example
```
Input:  "Write a script about why people are quitting 9-5 jobs"
Output: Full script with hook, main content, CTA + title suggestions
```

## 📄 License
MIT — free to use and modify.

---
*Built with n8n + Gemini + SearchAPI*
