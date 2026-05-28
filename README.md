# 🧠 BrainWise: Longitudinal Clinical Reasoner
**An Autonomous Behavioral Insight Engine for the Google Cloud Rapid Agent Hackathon**

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Track](https://img.shields.io/badge/Track-MongoDB_Partner_Bucket-47A248?logo=mongodb&logoColor=white)](#)
[![Stack](https://img.shields.io/badge/Frontend-FlutterFlow_%7C_Dart-02569B?logo=flutter&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Phase_1-Frontend_Decoupled-orange)](#)

BrainWise is a longitudinal self-awareness and decision-support tool. It moves beyond standard "wrapper AI" chatbots by utilizing a **multi-step agentic loop** to track emotional trends, apply time-decay logic, and generate clinically-inspired reflections over a rolling 30-day window.

This project is being actively developed for the **2026 Google Cloud Rapid Agent Hackathon**. 

---

## 🏗️ Current Repository Status: Phase 1 (Frontend Foundation)

This repository currently houses the **clean, decoupled UI architecture** built specifically for this hackathon. 

To ensure the fastest possible iteration on the AI reasoning logic, we have utilized complex custom Dart within a FlutterFlow boilerplate. The frontend has been completely stripped of traditional NoSQL database hooks and is currently configured to send raw, highly structured API payloads (mood metrics, sleep data, and journal text) to a placeholder middleware endpoint.

### 📱 Frontend Features (Available Now)
* **Secure Authentication Flow:** Ready to accept JWTs from the upcoming Cloud Run middleware.
* **Daily Logging Interface:** Capture of PCL-5-lite quick checks and unstructured text.
* **Developer "Reasoning Trace" UI:** A custom state-managed panel designed to visually render the upcoming backend agent's tool calls, MCP latency, and confidence scores in real-time during the demo.

---

## 🚀 The Agentic Roadmap: What's Coming Next

Over the next two weeks, this repository will be updated with the backend infrastructure required to complete the autonomous multi-step mission, competing in the **MongoDB Partner Track**.

### Phase 2: The Middleware Bridge
* **Cloud Run Deployment:** A lightweight, secure API gateway written to catch the Dart frontend payloads.
* **MongoDB Atlas Provisioning:** Structuring the `daily_logs` and `generated_insights` vector collections.

### Phase 3: The Brain (Google Cloud + MongoDB MCP)
* **Agent Builder & Gemini 3:** The core reasoning engine will be deployed on GCP.
* **Model Context Protocol (MCP):** We will integrate the official **MongoDB MCP server**, granting the Gemini agent the ability to execute secure read/write queries directly against the Atlas cluster.
* **The Autonomous Loop:** Upon a user logging an entry, the agent will autonomously query the past 30 days of data via MCP, run a time-decay analysis, and *write back* a structured JSON insight object to the database—all without human prompting.

---

## 🛠️ Tech Stack 

* **Frontend:** FlutterFlow, Custom Dart
* **Orchestration:** Google Cloud Agent Builder
* **LLM Reasoning:** Gemini 3
* **Database & Vector Store:** MongoDB Atlas
* **Integration Standard:** Model Context Protocol (MCP)
* **Middleware:** Google Cloud Run 

---

## 📄 License

This project is submitted to Devpost under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for complete details. This satisfies the open-source requirement for the Google Cloud Rapid Agent Hackathon.
