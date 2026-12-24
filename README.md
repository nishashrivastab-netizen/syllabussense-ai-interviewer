# SyllabusSense AI Interviewer (Multi-Workflow n8n Agent)

An automated, syllabus-strict technical mock interview agent built with **n8n**, **Google Gemini**, and **Google Drive** that dynamically indexes 59+ PDF class notes, handles missing-topic edge cases gracefully, and trains candidates to deliver structured interview answers.

## 1. Problem & Goal
Revising 59+ scattered PDF lecture notes across multiple modules and practicing concise, interview-ready responses manually is slow and unstructured. I engineered **SyllabusSense AI** to turn my personal Google Drive coursework into an interactive mock interviewer that tests me strictly from my notes and enforces real interview pacing.

## 2. How I Built It (System Architecture)
I designed a modular three-workflow architecture so the AI agent remains grounded in my coursework without hallucinating:
* **Main Orchestrator (`Notes Interview Coach`):** Built an **n8n AI Agent** powered by **Google Gemini** and **Simple Memory** to run progressive 5-question rounds (`Basic -> Medium -> Advanced`) per topic.
* **Dynamic Syllabus Indexer (`List All Notes` Sub-workflow):** Connected **Google Drive** with a **JavaScript Code Node** to fetch and group all 59 PDF lecture titles by subject (Data Analytics/EDA, Excel, SQL, Python, Gen AI).
* **On-Demand PDF Reader (`Read PDF Notes` Sub-workflow):** Built a search-and-parse pipeline (`Google Drive Search` -> `Download File` -> `Extract from PDF`) to extract exact lecture content before generating questions.
* **Strict Coaching Guardrails:** Configured a custom system prompt enforcing 50–80 word (30–45 sec) answer limits and structured feedback (`Definition + Example + Business Impact`).

## 3. Challenges I Faced & How I Fixed Them
Building a reliable production workflow required solving real bottlenecks step by step:
* **Preventing Infinite Search Loops:** Initially, unmatched topics or voice-to-text typos (e.g., `NA10` instead of `n8n`) returned empty Google Drive results, causing the agent to retry endlessly.
  * **Fix:** Enabled `Always Output Data`, inserted an `IF` branch (`Boolean($json.id)`), and routed empty searches to an explicit fallback message (`Edit Fields`) so the agent stops immediately.
* **Cutting Response Latency by 60%+:** Re-downloading and parsing full PDFs for every follow-up question slowed down the conversation.
  * **Fix:** Updated the agent logic to call `read_notes` only once per topic and rely on `Simple Memory` for Questions 2–5.
* **Eliminating Topic Recall Friction:** Manually remembering 59 individual PDF titles was impractical.
  * **Fix:** Created the `list-all-notes` tool so the agent automatically displays all available topics organized by subject at the start of every session.
* **Sub-Workflow Schema Mapping:** Resolved parameter-passing errors by defining typed input fields (`topic`) on the sub-workflow trigger and enabling AI-defined parameter resolution.

## 4. How the Final Workflow Works (Live Visual Proof)
🎥 **[Watch Live Demo Video (Google Drive)](https://drive.google.com/file/d/14DOtt8WQlAZDvSc7QXn7UTQs5a5zj0aj/view?usp=sharing)**
Once fixed, the system runs smoothly in three steps:
1. **Start & Browse:** On greeting, the agent indexes all 59 PDFs by category and asks which topic to begin with (or selects one automatically).
2. **Read Once & Question:** It parses the matching PDF once and asks one progressive question at a time without unnecessary filler.
3. **Evaluate & Coach:** After each reply, it checks accuracy and 30–45 second pacing, provides a model answer, and moves to the next question.

### 1. Main AI Interviewer & Live Chat Output
![Main AI Agent Workflow](Screenshots/main-workflow.png)

### 2. Dynamic Syllabus Indexing (`List All Notes` Sub-workflow)
![List All Notes Workflow](Screenshots/list-notes-workflow.png)

### 3. PDF Extraction & Conditional Error Handling (`Read PDF Notes` Sub-workflow)
![Read PDF Notes Workflow](Screenshots/read-pdf-workflow.png)

## 5. Key Outcome & Impact
* **Automated 59+ Lecture Notes:** Converted static PDF coursework into a voice-ready, self-paced interview simulator.
* **Zero-Loop Reliability:** Achieved 100% graceful error handling for missing topics and speech-to-text typos.
* **Interview Readiness:** Built consistent muscle memory for delivering crisp 50–80 word answers backed by practical examples.

## 6. How Others Can Use This Workflow
Anyone can deploy this project on their own n8n instance in 4 steps:
1. **Download Workflows:** Download `Notes Interview Coach.json`, `List All Notes.json`, and `Read PDF Notes.json` from this repository.
2. **Import Sub-Workflows:** In **n8n**, import `List All Notes.json` and `Read PDF Notes.json`, connect your **Google Drive** credentials, select your PDF notes folder, and click **Publish**.
3. **Import Main Agent:** Import `Notes Interview Coach.json`, connect your **Google Gemini** API key, and link both sub-workflow tools (`list-all-notes` and `read_notes`).
4. **Start Practicing:** Click **Publish**, open the chat window, and type *"Hi, start my interview"*.
