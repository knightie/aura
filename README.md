# AURA

**AURA** is an ambient, voice-first AI assistant designed to feel *present rather than intrusive*.
It combines real-time conversation, expressive feedback, and post-session summaries into a single, human-centric experience.

AURA is not a chatbot.
It is an **AI presence**.

---

## ✨ What AURA Is (and Is Not)

### AURA **is**

* 🎙️ Voice-first and conversation-native
* 🧠 Context-aware, session-based intelligence
* 🌫️ Ambient — always available, never demanding attention
* 🪞 Reflective — captures and summarizes conversations after they happen

### AURA is **not**

* A text-only chat interface
* A command-response bot
* A productivity dashboard with a microphone
* A “talking FAQ”

---

## 🎯 MVP Goal

The MVP focuses on **one thing done extremely well**:

> A natural, voice-based conversation with an AI presence, followed by a clear, useful post-conversation summary delivered asynchronously.

No feature bloat.
No premature optimization.
No fake intelligence.

---

## 🧩 Core MVP Features

### 1. Voice Conversation

* Real-time voice interaction
* Natural turn-taking
* Minimal UI distraction
* Text transcript optionally hidden during conversation

### 2. Expressive Feedback

* Visual presence (face, avatar, or abstract expression)
* Expression reacts to:

  * Listening
  * Thinking
  * Speaking
* No uncanny realism — clarity over imitation

### 3. Post-Session Summary

* Automatic summary generated after the session ends
* Key points, decisions, and follow-ups
* Delivered via:

  * Email (initial MVP)
  * In-app history (later)

---

## 🏗️ MVP Architecture (Simple by Design)

```
[ Mobile / Web App ]
        |
        |  (Voice)
        v
[ Real-time AI Conversation ]
        |
        |  (Session Ends)
        v
[ Summary Generator ]
        |
        v
[ Email / Archive ]
```

**Principles**

* Voice-first, UI-second
* Session-based, not chat-history based
* Async reflection beats real-time clutter

---

## 🚀 Getting Started (MVP)

### Prerequisites

* Node.js / Python (implementation choice)
* Microphone-enabled device
* Email service (SMTP or API)
* AI model access (voice + text)

### Run (placeholder)

```bash
# install dependencies
npm install

# start dev server
npm run dev
```

> This repo is intentionally MVP-first. Expect fast iteration, not polish.

---

## 🗺️ MVP Roadmap

### Phase 1 — Core MVP

* [ ] Voice input & output
* [ ] Basic expressive UI state
* [ ] Session-based transcript
* [ ] Automatic summary
* [ ] Email delivery

### Phase 2 — UX Refinement

* [ ] Improved expression mapping
* [ ] Conversation memory per session
* [ ] Better summaries (action-oriented)

### Phase 3 — Platform Thinking

* [ ] Session library
* [ ] User preferences
* [ ] Multiple personas / tones
* [ ] API / SDK exploration

---

## 🧠 Design Philosophy

* **Presence over precision**
* **Experience over features**
* **Calm over clever**
* **Human rhythm over machine speed**

If AURA ever feels noisy, pushy, or demanding — it’s a bug.

---

## 📌 Why “AURA”

An aura is something you feel before you notice it.
That’s the bar.

---

## 📄 License

TBD (MVP phase)

---

## 🙌 Status

🚧 **Active MVP build**
This project is intentionally early, focused, and evolving fast.

