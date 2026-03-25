# AI Resume Analyzer & Job Matching System

## 1. Project Overview
This project automates resume-to-job matching using NLP, vector search, and LLM-based reasoning. It processes multiple resumes against a target job description, ranks candidates, identifies skill gaps, and generates grounded improvement feedback.

Resume-job matching automation is useful because manual screening is time-consuming, subjective, and difficult to scale. This system provides a consistent, explainable, and fast first-pass evaluation that can support both job seekers and recruiters.

---

## 2. System Pipeline
### End-to-End Flow
1. Ingest resume PDFs and job description text.
2. Extract raw text from PDFs.
3. Clean and normalize text.
4. Generate semantic embeddings using SentenceTransformers (`all-MiniLM-L6-v2`).
5. Build/search FAISS vector index for candidate retrieval.
6. Extract skills from resume and job text.
7. Compute hybrid score (semantic + skills + experience).
8. Detect missing skills (skill gaps).
9. Generate RAG-style feedback from structured context.
10. Display ranked outputs in Streamlit.

### Architecture Flow Diagram
Resume PDF / Job Description  
→ Text Extraction  
→ Text Cleaning  
→ Embedding Generation (SentenceTransformers)  
→ FAISS Vector Search  
→ Skill Extraction  
→ Hybrid Scoring Engine  
→ Skill Gap Detection  
→ RAG-based Feedback Generation  
→ Streamlit Dashboard

---

## 3. Why This Architecture?
- **Embeddings**: Capture semantic meaning beyond exact keyword matches, improving robustness across phrasing variations.
- **FAISS vector search**: Enables efficient nearest-neighbor retrieval and ranking for multiple resumes.
- **Hybrid scoring system**: Balances semantic relevance, explicit skill alignment, and experience fit for practical screening.
- **RAG (structured context)**: Restricts LLM input to computed facts (scores, gaps, overlaps), improving grounding and reducing hallucinations.

---

## 4. Scoring Formula
Final Score =  
(0.5 × Semantic Similarity) +  
(0.3 × Skill Overlap Score) +  
(0.2 × Experience Match Score)

### Why each component?
- **Semantic Similarity (0.5)**: Core fit between candidate profile and job requirements in vector space.
- **Skill Overlap (0.3)**: Direct coverage of required skills, useful for transparent recruiter-style screening.
- **Experience Match (0.2)**: Heuristic check for years-of-experience alignment with role expectations.

---

## 5. Tech Stack
- Python
- Streamlit
- SentenceTransformers
- FAISS
- spaCy
- pdfplumber
- Ollama / Local LLM

---

## 6. Project Structure
```text
AI_Resume_Analyzer/
├─ app.py                  # Streamlit UI, orchestration, multi-resume ranking
├─ resume_parser.py        # PDF extraction + text cleaning
├─ skill_extractor.py      # Skill detection and overlap analysis
├─ embedding_engine.py     # SentenceTransformer embedding generation
├─ vector_store.py         # FAISS index build/search
├─ matcher.py              # Matching logic and metric aggregation
├─ scoring_engine.py       # Weighted hybrid score + experience matching
├─ llm_feedback.py         # RAG-style prompt construction + Ollama inference
├─ requirements.txt        # Python dependencies
└─ run_app.bat             # Windows convenience launcher
```

---

## 7. How to Run the Project Locally
### 1) Clone repository
```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2) Install dependencies
```bash
pip install -r requirements.txt
```

### 3) Download spaCy model
```bash
python -m spacy download en_core_web_sm
```

### 4) Pull Ollama model
```bash
ollama pull llama3
```

### 5) Start Ollama server
```bash
ollama serve
```

### 6) Run Streamlit app
```bash
python -m streamlit run app.py
```

---

## 8. Example Output
The dashboard provides:
- **Resume match score** (final hybrid score)
- **Ranked candidate list** (best-to-worst fit)
- **Missing skills** per resume (gap analysis)
- **LLM-generated feedback** grounded on structured match context

---

## 9. Known Limitations
- Experience detection currently uses regex heuristics (not full timeline parsing).
- Skill extraction depends on a predefined dictionary and may miss niche/domain terms.
- Resume formatting differences (tables, multi-column PDFs) can affect extraction quality.
- No recruiter feedback loop yet to recalibrate ranking quality over time.

---

## 10. Future Improvements
- Expand skill taxonomy (role-specific, industry-specific, ontology-driven mapping).
- Add JSON export for ranked results and analysis reports.
- Introduce embedding/vector caching for faster repeated searches.
- Fine-tune matching components with labeled recruiter outcomes.
- Add unit tests + CI pipeline for reliability and reproducibility.

---

## 11. Conclusion
This project demonstrates practical AI engineering across NLP preprocessing, embedding-based retrieval, vector indexing, explainable scoring, and grounded LLM feedback. It is intentionally lightweight but production-inspired, making it a strong portfolio artifact for AI/ML engineering interviews.
"# AI-RESUME-ANALYZER" 
