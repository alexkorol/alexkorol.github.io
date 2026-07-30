---
title: "Alexei Korol: Applied AI Engineer"
tagline: "LLM Agents, Evaluation Systems, RAG, Production Web Applications"
location: "Seattle, WA (PST)"
email: "alex.korol.ai@gmail.com"
github: "https://github.com/alexkorol"
linkedin: "https://linkedin.com/in/alexei-korol"
---
## Profile

Applied AI engineer who ships working systems and can explain every component: LLM agents with evaluation harnesses, production web applications with CI, and ten years of technical operations in a state-regulated device industry, where calibration, documentation, and auditability were the job, not an aspiration.

## Selected projects

GAIA agent: live Hugging Face Space; hybrid CodeAgent/ToolCallingAgent design, per-run tracing, failure categorization, deterministic answer normalization; 90% on the GAIA L1 evaluation (course pass bar: 30%).

repo2GPT: open-source codebase-to-context tool for LLM workflows; MIT licensed, tested, on GitHub.

## Experience

### Applied AI Engineer (Independent) · Aug 2021 to present · Remote

Applied AI systems, agents, and production web applications.

Agent systems and evaluation: Built and deployed a multimodal GAIA benchmark agent on Hugging Face Spaces (smolagents, OpenRouter backend): web research, revision-aware Wikipedia retrieval, file inspection, audio transcription, video analysis. Raised the evaluation from 75% to 90% via trace-driven failure analysis, a structured tool-calling fallback, and question-aware deterministic answer normalization, verified by a single-question regression harness so every fix was tested against the exact case that failed.

Production systems: Technical cofounder of Roomeefy, a roommate-matching web app live at app.roomeefy.pl: took it from zero production config to launched within 24 hours (production Supabase, Google OAuth, installable PWA, merge-to-main CI running tests and database migrations before deploy) and root-caused 7 launch-day incidents, including a release that shipped a literal placeholder string as an API key, found by inspecting the served bundle rather than trusting the dashboard, and a Postgres function-volatility bug caught and now guarded by a CI regression test.

Guards over patches: Every production failure converts into a permanent control: pinned dependency versions with dated review comments, a release validator that fails loudly on any non-key-shaped secret, and regression tests for bug classes plain unit tests cannot catch.

### Technical Specialist / Operations · Aug 2016 to present · Greater Seattle Area, WA

Interlock industry (state-regulated breath-alcohol measurement devices).

Regulated-device operations: Ten years on state-regulated measurement devices: calibration-sensitive diagnostics, documentation to compliance standards, escalation handling, and plain-language communication with customers and oversight stakeholders, where accuracy and auditability are non-negotiable.

## Core focus

LLM agent systems and tool use, evaluation and regression harnesses, retrieval, production CI/CD, regulated-domain documentation discipline.

## Technical skills

Python, TypeScript, JavaScript, React, FastAPI, SQL, Postgres, Git, GitHub Actions, Pandas, NumPy. AI platforms: OpenAI API, Anthropic API, Gemini, OpenRouter, Hugging Face Hub and Spaces, smolagents, LangChain, ChromaDB, Azure AI.

## Certifications

Hugging Face AI Agents Course, Certificate of Excellence, 2026. Microsoft Certified: Azure AI Engineer Associate, renewed 2026 (Credential ID 976E31E8B391D69C). Microsoft Certified: Azure AI Fundamentals (Credential ID 334CE3CCF750239E).

## Education

Self-directed AI/ML study, 2016 to present (Stanford CS229, fast.ai, DeepLearning.AI).
