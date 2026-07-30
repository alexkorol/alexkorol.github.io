---
title: "Alexei Korol: Applied AI Engineer"
location: "Seattle, WA"
email: "alex.korol.ai@gmail.com"
github: "https://github.com/alexkorol"
linkedin: "https://www.linkedin.com/in/alexei-korol/"
---
## Profile

AI engineer working on LLM agents, evaluation, and RAG. Hugging Face and Azure AI certified. Technical support background. Self-taught, with production systems live today: a multimodal agent benchmarked on GAIA and a deployed web app serving real users. Every project below is public or verifiable, and I can explain every component in it.

## Selected work

### GAIA benchmark agent

Passed the Hugging Face AI Agents course in July 2026 with a deployed multimodal agent scoring 90% (18 of 20) on the GAIA Level 1 final assignment; the course pass bar is 30%. Hybrid smolagents architecture: a CodeAgent with a ToolCallingAgent fallback, web research, revision-aware Wikipedia retrieval through the MediaWiki API, file and spreadsheet and PDF inspection, audio transcription, and video analysis. Development was trace driven: failure analysis on agent traces, question-aware deterministic answer normalization, and a single-question regression harness. Live on Hugging Face Spaces.

### Roomeefy

Student roommate-matching web app, live at app.roomeefy.pl since July 27, 2026. Technical cofounder; all production engineering is mine: Supabase auth, Postgres, and Realtime with a designed polling fallback, Google OAuth, an installable PWA, and merge-to-main CI that runs tests and database migrations before the Vercel deploy. Built the iOS TestFlight lane. Root-caused 7 launch incidents within 24 hours, including a release that shipped a placeholder string as an API key (found by inspecting the served JS bundle) and a Postgres function volatility bug. Both are now blocked by permanent guards: a release validator and a CI regression test.

### repo2GPT

Repository-to-LLM-context tool that flattens a codebase into a file-tree map and consolidated, token-aware artifacts for coding agents. Ships as a CLI, a FastAPI service, a React dashboard, and an MCP server. MIT licensed, tested, 10+ GitHub stars.

### WIZARD orb engine

WebGL2 health and mana orbs for a game UI ("Vessels of Life & Mana"). One fragment shader draws both liquids; six AI-generated art plates provide the vessel art. Ships as a single self-contained HTML file with a live demo.

### Spaced-repetition learning app

A spaced-repetition learning app, React/TypeScript PWA, native iOS build in progress.

## Experience

### Applied AI Engineer, Independent - Aug 2021 to present

Started in the VQGAN/CLIP notebook era and progressed to agents, evaluation pipelines, and retrieval systems. Current work is listed above; earlier work includes generative image pipelines, local inference, and fine-tuning experiments.

### Technical Specialist / Operations, interlock industry - Aug 2016 to present

Greater Seattle Area. Install, calibrate, and troubleshoot state-regulated breath-alcohol measurement devices. Field-service work where reliability, documentation, and repeatable process are operational requirements.

## Certifications

Hugging Face AI Agents Course, Certificate of Excellence, 2026. Microsoft Certified: Azure AI Engineer Associate, renewed 2026, expires June 19, 2027 (Credential ID 976E31E8B391D69C). Microsoft Certified: Azure AI Fundamentals (Credential ID 334CE3CCF750239E).

## Education

Self-directed AI/ML study, 2016 to present: Stanford CS229, fast.ai Practical Deep Learning, and DeepLearning.AI coursework.
