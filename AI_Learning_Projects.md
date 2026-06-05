# AI Portfolio Roadmap (Beginner → Intermediate)

## Overview

This document outlines a progressive set of 5 AI projects designed to build practical skills in:

* API integration
* LLM usage
* RAG (Retrieval-Augmented Generation)
* Agent-based systems
* Workflow automation

These projects are designed to be achievable using coding assistance tools (Copilot/LLMs) while building a strong GitLab portfolio.

---

# 🟢 Project 1 — Smart API Assistant (Weather + Advisor Bot)

## Goal

Build a chatbot that uses real-world APIs to answer contextual questions.

## Features

* Fetch weather data using API
* Answer questions like:

  * “Do I need an umbrella today?”
  * “Is it good for jogging in Doha?”
* LLM interprets API response and generates recommendations

## Tech Stack

* Python
* OpenWeather API / WeatherAPI
* OpenAI or Groq API
* Streamlit (optional UI)

## Skills Learned

* API integration
* Prompt engineering
* Basic AI agent behavior

---

# 🟡 Project 2 — Personal Document Q&A (RAG System)

## Goal

Build a system that allows users to upload documents and ask questions.

## Features

* Upload PDF / text files
* Ask questions like:

  * “Summarize this document”
  * “What are key points?”
* Semantic search using embeddings

## Tech Stack

* Python
* LangChain or LlamaIndex
* FAISS / ChromaDB
* OpenAI / embedding model API

## Skills Learned

* Embeddings
* Chunking strategies
* Vector databases
* RAG pipeline design

---

# 🟠 Project 3 — Smart Task Manager with AI Prioritization

## Goal

Create a task manager where AI helps prioritize and organize tasks.

## Features

* Add tasks manually
* AI ranks tasks by priority
* Suggests scheduling
* Estimates task importance

## Example Output

* High priority: “Finish report”
* Medium priority: “Call bank”
* Low priority: “Watch tutorial”

## Tech Stack

* Python / Node.js
* SQLite or JSON storage
* OpenAI / Groq API
* Optional Streamlit UI

## Skills Learned

* Structured data processing
* Decision-making with LLMs
* Product thinking

---

# 🔵 Project 4 — Multi-Tool AI Agent (LangChain Tools System)

## Goal

Build an AI agent capable of using multiple tools to solve problems.

## Features

* Internet search tool integration
* Summarization tool
* Calculator or reasoning tool
* Multi-step responses

## Example

User: “Summarize AI trends and calculate average salary growth”

Agent:

1. Searches data
2. Summarizes findings
3. Performs calculations
4. Returns final structured answer

## Tech Stack

* Python
* LangChain (tool calling)
* SerpAPI or similar
* OpenAI / Groq API

## Skills Learned

* Tool-based agents
* Orchestration logic
* Multi-step reasoning systems

---

# 🔴 Project 5 — AI Workflow Automation System (LangGraph)

## Goal

Build an AI system that executes structured workflows using agents.

## Features

* Multi-step workflow execution
* State-based decision making
* Task routing logic
* Logging of each step

## Example Workflow

Customer request processing:

1. Classify request
2. Route to appropriate handler
3. Generate response
4. Validate output
5. Log result

## Tech Stack

* Python
* LangGraph
* JSON-based workflow definitions
* OpenAI / Groq API

## Skills Learned

* Workflow automation
* State machines in AI systems
* Advanced agent design

---

# 📊 Learning Progression Summary

| Level | Project              | Core Skill                     |
| ----- | -------------------- | ------------------------------ |
| 1     | Weather AI Assistant | API + LLM basics               |
| 2     | Document RAG System  | Retrieval-Augmented Generation |
| 3     | Task Manager AI      | AI reasoning + product logic   |
| 4     | Multi-Tool Agent     | Tool usage + orchestration     |
| 5     | Workflow AI System   | Agent workflows + LangGraph    |

---

# 🚀 Final Notes

* Start simple and iterate
* Use Copilot/LLMs for acceleration, not dependency
* Focus on understanding system design
* Each project should be independently deployable and documented in GitLab.
