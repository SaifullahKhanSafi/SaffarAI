# 🏔️ SaffarAI: Context-Aware Tourism RAG System

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-LangChain%20%7C%20Transformers-green)](https://huggingface.co/)
[![Model](https://img.shields.io/badge/LLM-Zephyr--7B-orange)](https://huggingface.co/HuggingFaceH4/zephyr-7b-beta)
[![Quantization](https://img.shields.io/badge/Quantization-4--bit%20(NF4)-purple)]()
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

**SaffarAI** is an intelligent, Retrieval-Augmented Generation (RAG) chatbot designed to revolutionize tourism in Pakistan. It addresses the critical issue of "AI Hallucination" by grounding its responses in a verified, custom-curated knowledge base of 270+ destinations. Unlike generic tools like ChatGPT, SaffarAI provides **safety-aware**, **budget-conscious**, and **season-specific** travel advice using a specialized two-stage retrieval pipeline.

---

## 📂 Repository Structure

This repository contains all the core components of the project:

```text
SaffarAI/
│
├── SaffarAI_RAG_Model.ipynb        # 🧠 MAIN CODE: The complete RAG pipeline (Data Loading -> Retrieval -> Generation)
├── SaffarAI_Report.pdf             # 📄 REPORT: Detailed project documentation, methodology, and screenshots
├── SaffarAI_Paper.pdf              # 📝 PAPER: Research paper formatted for Springer LNCS (Methodology & Math)
├── SaffarAI_RealTime_Enriched.csv  # 💾 DATA: The knowledge base containing 270+ verified destinations
└── README.md                       # ℹ️ INFO: This documentation file
