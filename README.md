# SyllabusSense AI Interviewer (Multi-Workflow n8n System)

An intelligent, syllabus-strict technical interview agent built with **n8n**, **Google Gemini**, and **Google Drive** that dynamically indexes 60+ PDF lecture notes, handles missing-topic edge cases gracefully, and conducts structured mock interviews.

## 1. Problem & Goal
Revising 60+ scattered PDF lecture notes and practicing concise, interview-ready answers manually is difficult. I engineered **SyllabusSense AI** to turn my personal Google Drive coursework into an interactive mock interviewer that tests me strictly from my syllabus and trains me to answer within real interview time limits.

## 2. System Architecture (How I Built It)
* **Main Orchestrator (`Notes Interview Coach`):** Configured an **n8n AI Agent** powered by **Google Gemini** and **Simple Memory** to run progressive 5-question rounds (`Basic -> Medium -> Advanced`) per topic.
* **Dynamic Syllabus Indexing (`List All Notes` Sub-workflow):** Built a Google Drive + JavaScript aggregation pipeline (`Code Node`) that scans my repository of 60 PDF notes and categorizes them by subject (Excel, SQL, Python, Statistics, Gen AI).
* **On-Demand PDF Extraction (`Read PDF Notes` Sub-workflow):** Designed a search-and-parse pipeline (`Google Drive Search` -> `Download` -> `Extract from PDF`) so the agent reads the exact lecture PDF before generating questions.
* **Interview Coaching Guardrails:** Engineered a custom system prompt enforcing 50–80 word (30–45 sec) answer limits and structured feedback (`Definition + Example + Impact`).

### Live Workflow Preview
![SyllabusSense AI Workflow](workflow.png)

## 3. Iterative Improvements & Challenges Solved
Building a reliable multi-tool agent required solving real production bottlenecks step by step:
* **Preventing Infinite Search Loops:** Initially, unmatched topics or voice-to-text typos (e.g., `NA10` instead of `n8n`) returned empty Google Drive results, causing the agent to retry endlessly. **Fix:** Enabled `Always Output Data`, inserted an `IF` branch (`Boolean($json.id)`), and routed empty searches to an explicit fallback message (`Edit Fields`) so the agent halts immediately.
* **Cutting Response Latency by 60%+:** Re-downloading and parsing full PDFs for every follow-up question made the chat slow. **Fix:** Refined the agent workflow rules to execute `read_notes` only once per topic and rely on `Simple Memory` for Questions 2–5.
* **Eliminating Topic Recall Friction:** Remembering 60 individual lecture titles was impractical. **Fix:** Added the `list-all-notes` tool so the agent automatically inspects and organizes all available PDFs at the start of every session.
* **Sub-Workflow Schema Mapping:** Fixed parameter-passing errors by defining typed input schemas (`topic`) on the sub-workflow trigger and enabling AI-defined parameter resolution.

## 4. Impact & Outcome
* **Zero-Friction Daily Revision:** Converted 60 static PDF notes into a voice-ready, self-paced interview simulator.
* **Real Interview Readiness:** Enforces structured 30–45 second responses strictly grounded in coursework without hallucinations.

## Quick Setup
1. Download all three `.json` workflow files from this repository.
2. Import `List All Notes.json` and `Read PDF Notes.json` into **n8n**, connect your **Google Drive** credentials, and publish both.
3. Import `Notes Interview Coach.json`, connect **Google Gemini**, link the two sub-workflow tools, and start chatting.
4.
