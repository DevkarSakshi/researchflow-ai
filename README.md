<div align="center">

# 🧠 ResearchFlow AI

### A Multi-Agent Platform for Academic Workflow & Research Paper Intelligence

[![Status](https://img.shields.io/badge/Status-Under%20Development-yellow?style=flat-square)](#project-status)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C?style=flat-square)](https://www.langchain.com/langgraph)
[![Gemini API](https://img.shields.io/badge/LLM-Gemini%20API-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com)

**ResearchFlow AI** is a proposed multi-agent platform designed to help students manage their academic workflow and research activities through coordinated AI agents—combining academic planning with research paper intelligence in a single workspace.

</div>

---

## Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [AI Agent Architecture](#-ai-agent-architecture)
- [System Workflow](#️-system-workflow)
- [Technology Stack](#️-technology-stack)
- [Research Direction](#-research-direction)
- [Future Scope](#-future-scope)
- [Team Members](#-team-members)
- [Project Guide](#-project-guide)
- [Project Status](#-project-status)
- [License](#-license)

---

## 🎯 Project Overview

Students typically juggle disconnected tools for coursework planning, literature surveys, paper analysis, citations, and deadlines. **ResearchFlow AI** unifies these steps into an integrated platform where specialized AI agents collaborate through a central orchestrator—sharing relevant student and research context while keeping the human in the loop for final decisions.

---

## 🚀 Key Features

### Academic Workflow
- Student academic profile management
- Syllabus and academic task tracking
- Exam and assignment deadline management
- Academic milestone tracking
- Personalized academic workflow support

### Research Paper Intelligence
- Relevant research paper discovery
- Paper content analysis (methodology, datasets, results, and limitations)
- Structured multi-paper comparison
- Research gap identification
- Research direction and methodology suggestions
- Citation and reference organization
- Research output quality and consistency review

### Multi-Agent Collaboration
- Orchestrator-based task decomposition
- Specialized AI agents for focused research tasks
- Coordination between research and academic workflow agents
- Human-in-the-loop approval of recommendations

---

## 🤖 AI Agent Architecture

| Agent | Responsibility |
| --- | --- |
| **Orchestrator Agent** | Breaks research problems into sub-tasks and coordinates all downstream agents |
| **Literature Agent** | Discovers and retrieves relevant research papers |
| **Paper Intelligence Agent** | Extracts methodology, datasets, results, and limitations |
| **Comparison Agent** | Produces structured side-by-side comparisons across papers |
| **Gap Agent** | Identifies open problems and research gaps |
| **Idea Agent** | Suggests potential research directions |
| **Methodology Agent** | Recommends suitable research methodologies |
| **Citation Agent** | Organizes references and citations |
| **Reviewer Agent** | Evaluates research output quality and internal consistency |
| **Academic Workflow Agent** | Tracks academic milestones, tasks, and deadlines in parallel |

---

## 🏗️ System Workflow

```text
                ┌──────────────────────────┐
                │ Student Research Problem │
                └────────────┬─────────────┘
                             ▼
                ┌──────────────────────────┐
                │    Orchestrator Agent    │◄────┐
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │    Literature Agent      │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │ Paper Intelligence Agent │     │  Parallel Tracking:
                └────────────┬─────────────┘     │  Academic Workflow Agent
                             ▼                   │  (Milestones, Tasks,
                ┌──────────────────────────┐     │   & Deadlines)
                │     Comparison Agent     │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │        Gap Agent         │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │        Idea Agent        │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │    Methodology Agent     │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │      Citation Agent      │     │
                └────────────┬─────────────┘     │
                             ▼                   │
                ┌──────────────────────────┐     │
                │      Reviewer Agent      │─────┘
                └────────────┬─────────────┘
                             ▼
                ┌──────────────────────────┐
                │   Final Research Plan /  │
                │    Research Insights     │
                └────────────┬─────────────┘
                             ▼
                ┌──────────────────────────┐
                │      Human Approval      │
                └──────────────────────────┘

## 🛠️ Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React, TypeScript, Vite |
| **Backend** | Python, FastAPI |
| **AI / LLM** | Gemini API |
| **Multi-Agent Orchestration** | LangGraph |
| **RAG & Vector Search** | RAG, FAISS |
| **Database** | MongoDB |

---

## 📚 Research Direction

This project is inspired by research on **Agentic AI in Education** and focuses on applying multi-agent collaboration to academic workflow management and research-paper intelligence. It explores how specialized agents can collaborate, share context, and deliver structured recommendations while keeping students actively involved in final decision-making.

---

## 🔮 Future Scope

- Integration with college / LMS systems
- Personalized AI tutoring
- Academic performance prediction
- Teacher / faculty dashboard
- Voice and multimodal interaction
- Advanced explainability for agent decisions
- Improved human-in-the-loop collaboration
- Enhanced research evaluation and validation

---

## 👥 Team Members

| Sr. No. | Name | TUF ID |
| --- | --- | --- |
| 1 | Aishwari Tokalwar | `TU4F2324004` |
| 2 | Sakshi Devkar | `TU4F2324009` |
| 3 | Utkarsha Pattebahadur | `TU4F2324036` |
| 4 | Nikhil Rikame | `TU4F1819047` |

---

## 👩‍🏫 Project Guide

**Prof. Sonal Shirbate**  
Department of Information Technology  
Terna Engineering College, Nerul, Navi Mumbai

---

## 📌 Project Status

**Under Development** — Core research workflow, authentication, research history, academic workflow features, and supporting platform functionality are being implemented incrementally.

---

## 📄 License

This project is developed as an academic project.

                
