<p align="center">
  <img src="https://github.com/user-attachments/assets/341f05c9-be5e-482f-bd89-639925f9dc57" alt="Awaz-e-Nisa logo" width="400" />
</p>

<h1 align="center">Awaz-e-Nisa</h1>

<p align="center"><b>The Voice of Women — آواز‑نساء</b></p>

<p align="center">A bilingual, multimodal RAG-powered legal assistant built to make legal information accessible to women in Pakistan.</p>

---

## 📖 About the Name

**Awaz-e-Nisa** comes from Urdu/Arabic: *Awaz* (آواز) means **"voice"**, and *Nisa* (نساء) means **"women."** Together, the name translates to **"The Voice of Women"** — reflecting the project's core mission: giving women a clear, accessible voice to understand and assert their legal rights, regardless of language, literacy, or access barriers.

## 🧭 What is Awaz-e-Nisa?

Awaz-e-Nisa is a **bilingual (English/Urdu)**, **multimodal Retrieval-Augmented Generation (RAG) legal assistant** designed to help women navigate legal information more easily. Instead of requiring users to read dense legal text, the system accepts **text, voice, and image (OCR) input** and responds conversationally in the user's preferred language — bridging the gap between complex legal documents and everyday understanding.

### Key Features

- 🗣️ **Voice Input** — Speak your legal question; powered by Whisper for speech-to-text transcription.
- 🌐 **Bilingual Support** — Understands and responds in both English and Urdu.
- 📄 **Document/Image Understanding (OCR)** — Extract and query information from scanned legal documents or images.
- 🔎 **Retrieval-Augmented Generation (RAG)** — Answers are grounded in a curated legal knowledge base rather than hallucinated, using a vector database for context retrieval.
- 💬 **Conversational Legal Assistant** — Powered by the Gemini API via LangChain for natural, context-aware responses.

## 🏗️ Tech Stack

| Component | Technology |
|---|---|
| LLM Orchestration | LangChain |
| Language Model | Google Gemini API |
| Vector Database | ChromaDB |
| Speech-to-Text | OpenAI Whisper |
| OCR | Image/Document text extraction |
| Backend | Python |

## 📁 Project Structure

```
Awaz-e-Nisa/
├── app.py                 # Main application entry point
├── database.py            # Database connection and management
├── legal_advisor.py       # Core RAG / legal reasoning logic
├── check_db.py            # Database verification utility
├── update_db.py           # Script to update/refresh the knowledge base
├── test_accuracy.py       # Accuracy testing script
├── data/                  # Legal source documents / knowledge base data
├── db/                    # Vector database (ChromaDB) storage
├── scripts/               # Helper scripts
├── requirements.txt       # Python dependencies
└── logo.jpeg              # Project logo
```

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- A Gemini API key

### Installation

```bash
git clone https://github.com/noumanahmad-na/Awaz-e-Nisa.git
cd Awaz-e-Nisa
pip install -r requirements.txt
```

### Running the App

```bash
python app.py
```

## 🎓 Project Background

Awaz-e-Nisa was built as the **capstone project for the Samsung Innovation Campus AI Training Program**, developed by a **team of 4 students at COMSATS University Islamabad**. The project reflects the program's emphasis on applying AI for real-world social impact — in this case, using multimodal and multilingual AI to improve access to legal awareness and support for women.

## 👥 Team & Contributors

Built by a 4-member team as part of the Samsung Innovation Campus AI Training Program at COMSATS University Islamabad.

- **Nouman Ahmad** — [GitHub](https://github.com/noumanahmad-na)
- **Muhammad Asif** — [GitHub](https://github.com/AsifMarwat)

## 📜 License

This project was developed for educational purposes as part of the Samsung Innovation Campus program.

---

<p align="center"><i>Giving every woman a voice to understand her rights.</i></p>
