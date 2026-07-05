# -StudyPilot-a-multi-agent-AI-study-assistant-
# StudyPilot — Multi-Agent AI Study Assistant

StudyPilot is a voice/chat AI agent (built on Voiceflow) that routes student requests 
to seven specialized sub-agents instead of using one generic prompt.

## Architecture
- **Main Agent** — classifies intent and routes to the right specialist
- **Concept Tutor** — explains topics, step-by-step problem solving
- **Study Planner & Scheduler** — builds day/week study plans with deep work + spaced repetition
- **Exam & Revision Coach** — topic-weighted revision plans, active recall, mock tests
- **Focus Coach** — Pomodoro-style "study with me" accountability sessions
- **Roadmap & Career Mentor** — phased learning roadmaps, project/portfolio guidance
- **Research & Writing Assistant** — outlines, lit reviews, citation-safe writing help
- **Progress Tracker** — lightweight weekly review + task tracking

## Demo
https://screenapp.io/app/v/32UDJLBEKs

## Tools used
Web search, internal knowledge base retrieval, Google Sheets tracking, 
Gmail/SMS reminders (opt-in only)

## Tech
Built with Voiceflow's agentic workflow builder.
