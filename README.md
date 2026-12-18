# Luminara — AI Powered Cyber Threat Detection & Awareness Platform

> **"See the threat before it sees you."**

Luminara is a mobile-first AI cybersecurity assistant that helps everyday users detect phishing messages, deepfake media — while building cybersecurity awareness through daily learning streaks.

---


## Tech Stack

| Layer | Technology |
|---|---|
| Mobile | react native |
| Backend | Python 3.11 + FastAPI |
| Database | PostgreSQL via Supabase |
| Auth | JWT (RS256) + Supabase Auth |
| Phishing AI | BERT (`ealvaradob/bert-finetuned-phishing`) + RoBERTa URL layer |
| Audio Deepfake | AASIST (`clovaai/aasist`) |
| Video Deepfake | GenConViT ensemble + CLIP frame features |
| QR + URL Threat | VirusTotal API + Google Safe Browsing API |
| AI Orchestration | Custom AI Security Agent (rule-based + NLP classifier) |
| Containerisation | Docker + Docker Compose |


## Naming

**Luminara** (Latin: *lumen* = light) — illuminating threats before they reach you.
Tagline: *"See the threat before it sees you."*
