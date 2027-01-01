<p align="center">
  <img src="logo.jpeg" alt="Awaz-e-Nisa logo" width="350">
</p>

<h1 align="center">Awaz-e-Nisa</h1>
<p align="center"><b>آواز‑نساء — The Voice of Women</b></p>
<p align="center">A bilingual RAG legal assistant that makes Pakistani law easier for women to understand.</p>

---

## 📖 Overview

Legal information is often written in dense language that is hard to follow. **Awaz-e-Nisa** lets users ask questions in **English, Urdu or Roman Urdu** and answers them using a knowledge base of **164 Pakistani legal documents**, including laws, court judgments and human rights reports.

The name combines *Awaz* (آواز, "voice") and *Nisa* (نساء, "women").

## ✨ Features

- **Legal chat** that replies in the user's language and cites sections where available
- **Two modes:** simple explanations for general users, technical answers for legal professionals
- **Case tools:** case merits, counter arguments and timeline estimates
- **Legal draft generator** with PDF download
- **Document analysis** for uploaded PDFs and images (OCR in English and Urdu)
- **Accounts and guest mode**, with light and dark themes

## ⚙️ How It Works

1. Legal PDFs are split into chunks and converted into embeddings.
2. The embeddings are stored in a ChromaDB vector database.
3. For each question, the 5 most relevant chunks are retrieved.
4. Gemini writes the answer using that context.

## 🏗️ Tech Stack

| Component | Technology |
|---|---|
| Interface | Streamlit |
| RAG framework | LangChain |
| Language model | Google Gemini |
| Embeddings | all-MiniLM-L6-v2 (Hugging Face) |
| Vector database | ChromaDB |
| OCR and PDF reading | Tesseract, OpenCV, pdfplumber |
| User data | SQLite |

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or 3.11
- A [Google Gemini API key](https://aistudio.google.com/apikey)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) with the Urdu language pack (for image analysis)

### Installation

```bash
git clone https://github.com/noumanahmad-na/Awaz-e-Nisa.git
cd Awaz-e-Nisa
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project folder:

```
GOOGLE_API_KEY=your_api_key_here
```

### Build the database and run

```bash
python scripts/ingest_data.py
streamlit run app.py
```

Building the database is needed only the first time, or when the documents in `data/` change.

## 📁 Project Structure

```
Awaz-e-Nisa/
├── app.py               # Streamlit interface
├── legal_advisor.py     # RAG chains and prompts
├── database.py          # Users and chat history
├── data/                # Legal source documents (PDF)
├── scripts/             # Database ingestion and test helpers
├── requirements.txt
└── logo.jpeg
```

<!-- Add a screenshot: save it as screenshot.png, then remove these comment marks.
## 🖼️ Screenshot
<p align="center"><img src="screenshot.png" alt="Awaz-e-Nisa chat screen" width="800"></p>
-->

## ⚠️ Disclaimer

Awaz-e-Nisa gives general legal information, not legal advice. AI answers can be wrong or outdated, so confirm important matters with a qualified lawyer. In an emergency, call the police on **15**.

## 👥 Team

Built by a team of four as the capstone project of the **Samsung Innovation Campus AI Training Program** at COMSATS University Islamabad.

- **Nouman Ahmad** · [GitHub](https://github.com/noumanahmad-na) · [LinkedIn](https://linkedin.com/in/noumanahmad-na)

## 📜 License

Developed for educational purposes as part of the Samsung Innovation Campus program.

---

<p align="center"><i>Giving every woman a voice to understand her rights.</i></p>
