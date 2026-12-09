# AI Chatbot for WordPress — Setup Guide

A step-by-step guide to adding an AI chatbot to a WordPress site — the same workflow I use for client sites. No code needed; the free tier of the tools below is enough to start.

## What you will build

A chatbot that:

- Answers visitors from your own site content and FAQs
- Captures leads (name, email, service) one question at a time
- Never invents services, prices or contact details — it says when it does not know, and points the visitor to you

## What you need

- A WordPress site with admin access
- A free Google AI Studio account (for a free Gemini API key)
- The **AI Engine** plugin (free version)

## Steps

### 1. Get a free Gemini API key

1. Go to Google AI Studio and sign in with a Google account.
2. Create an API key. Copy it — you will paste it into WordPress in the next step.
3. Keep the key private. Never paste it into a public page, post or chat.

### 2. Install the chatbot plugin

1. In WordPress admin, go to **Plugins → Add New** and search for **AI Engine**.
2. Install and activate it.
3. Go to **AI Engine → Settings**, paste your Gemini API key, and save.
4. Pick a model — a fast, lightweight one (e.g. Gemini Flash) is enough for a support chatbot.

### 3. Train it on your business

A chatbot is only as good as what it knows. Give it:

- Your services — what you offer, in plain words
- Your FAQs — the questions visitors actually ask, with short answers
- Your contact details and service area

Do not let it guess. If a visitor asks about something it was not trained on, it should answer that it does not know and offer to connect them with you.

### 4. Set the behaviour rules

Write a short instruction for the chatbot, for example:

> You are the assistant for [business name]. Answer only from the information given here. Never invent services, prices or contact details. If you do not know, say so and ask the visitor to leave their details so the owner can reply.

### 5. Set up lead capture

- Ask for name, email and service — one question at a time, not all at once.
- Tell visitors what happens next (e.g. "we reply within one business day").
- Read the captured leads in the plugin's Discussions/Chats area, and reply to them.

### 6. Design the chat window

- Give the chatbot a name (e.g. "[Business] Assistant").
- Match the colours to the site.
- Switch on the chat bubble for desktop and mobile, and test both.

### 7. Add spam protection

- If the site already has reCAPTCHA on its forms, keep it — the chatbot should not open a new spam door.
- Check the first days of conversations for spam or nonsense, and block what shows up.

### 8. Test before you call it done

- Ask the questions a real visitor would ask — prices, services, location, hours.
- Try a question it cannot answer, and check it says so instead of inventing an answer.
- Test on desktop and on a phone.
- Ask a friend to try to break it.

### 9. Maintain it

- Read new conversations weekly — they show what visitors actually want.
- Add any question that comes up twice to the training content.
- Re-train when services or prices change. A stale chatbot is worse than no chatbot.

## What the free setup does not do

- **Email delivery of leads** — that needs the plugin's Pro version. On the free version, leads are read inside WordPress admin, and old conversations are kept for a limited time.
- **Voice or phone calls** — this is a text chatbot only.

## Who wrote this

Tonoy Imran, a Sydney-based freelancer — I add AI chatbots to WordPress sites on Fiverr: [fiverr.com/tonoyimran](https://www.fiverr.com/tonoyimran). Founder, [Rise Pilot Digital](https://risepilotdigital.com).
