
# Romaisa

BS Artificial Intelligence student at FAST-NUCES Islamabad, exploring Machine Learning, Deep Learning, NLP, Computer Vision, and applied AI systems through research and hands-on projects.

Interested in building practical AI solutions, experimenting with different model architectures, and applying machine learning to real-world problems.

---

## Projects

### 1. AI-Based Intrusion Detection for Encrypted Network Traffic — Research Project

🔗 [GitHub Repository](https://github.com/Ru-1234/AI-Intrusion-Detection-Encrypted-Traffic)

Lightweight open-set intrusion detection system for encrypted (TLS/SSH) network flows, written up as a Springer Nature-style research paper.

- Compact MLP encoder (7,092 parameters) with a prototype-based open-set scoring head.
- 241K cleaned encrypted-port flows from CIC-IDS-2017 and CSE-CIC-IDS2018, with temporal (not random) splits.
- Benchmarked against 7 baselines (Random Forest, XGBoost, Isolation Forest, Mahalanobis, etc.) across closed-set, leave-one-family-out and cross-dataset protocols.
- 0.38 ms per flow on a single CPU thread — 21× faster than Random Forest and 3.1× faster than XGBoost.
- Cross-dataset recalibration using 1,000 unlabeled benign flows restores approximately 1% false-positive rate.
- Explainable alerts with Integrated Gradients and Expected Gradients.

**Stack:** Python · PyTorch · scikit-learn · XGBoost · SHAP · Pandas · NumPy · LaTeX

---

### 2. Cross-Script Civic QA — Multilingual NLP & Information Retrieval

🔗 [GitHub Repository](https://github.com/Ru-1234/Cross-Script-Civic-QA)  
🌐 [Live Demo](https://cross-script-civic-qa-mu.vercel.app/)

Cross-script civic question-answering system for Pakistani e-governance, supporting Urdu, Roman Urdu, and English queries to retrieve verified, citation-backed answers from official government sources.

- Supports multilingual and code-mixed queries across Urdu script, Roman Urdu, and English.
- Implements Unicode normalization, script detection, and Roman Urdu spelling normalization.
- Combines BM25 keyword retrieval with multilingual semantic search using multilingual-e5-small.
- Implements hybrid retrieval using Reciprocal Rank Fusion (RRF).
- Uses confidence calibration and abstention mechanisms to avoid unsupported answers.
- Provides source-grounded responses with document references, URLs, and passage-level traceability.
- Evaluates retrieval performance using Recall@1, Recall@5, MRR@5, citation support, abstention, and cross-script consistency.
- Runs multilingual embedding inference locally in the browser using transformers.js.

**Stack:** TypeScript · Next.js · multilingual-e5-small · BM25 · Reciprocal Rank Fusion · transformers.js · ONNX · Vercel

---

### 3. Air Quality Forecasting — ML Paper Reproduction & Research

🔗 [GitHub Repository](https://github.com/Ru-1234/Air-Quality-Forecasting-ML)

Reproduction and critical evaluation of a 2025 research paper predicting hourly benzene levels on the UCI Air Quality dataset, written up as an IEEE conference-style paper.

- Re-implemented 10 regression models, Bayesian optimization using Optuna, stacking, SHAP and PDP analysis.
- Investigated the relationship between benzene measurements and low-cost sensor readings.
- Conducted staged evaluation to assess realistic model deployment.
- Implemented true forecasting (1-hour, 6-hour, and 24-hour ahead) against persistence and seasonal-naive baselines.
- Conducted sensor-failure stress tests, fallback model evaluation, and seasonal drift analysis.
- Performed multi-seed experiments with time-ordered cross-validation.

**Stack:** Python · scikit-learn · XGBoost · LightGBM · CatBoost · Optuna · SHAP · Pandas · NumPy · LaTeX

---

### 4. Cinematic Intelligence System — Multimodal AI

🔗 [GitHub Repository](https://github.com/Ru-1234/cinematic-intelligence-system)

Multimodal AI pipeline for video understanding and cinematic trailer generation.

- YOLO11 object detection with ROI darkening on full-length videos.
- Extracted motion, brightness, object density, and scene-cut-rate features.
- Applied Logistic Regression for video clip classification.
- Implemented greedy top-5 clip selection with per-frame visual effects.
- Integrated BLIP image captioning with NLP-based text transformation.
- Generated narration using Coqui TTS with audio effects.
- Automated final video production using FFmpeg.

**Stack:** Python · YOLO11 · OpenCV · scikit-learn · MoviePy · BLIP · Coqui TTS · Pillow · SciPy · FFmpeg

---

### 5. Online News Popularity — ML & Statistical Analysis

🔗 [GitHub Repository](https://github.com/Ru-1234/online-news-popularity)

Machine learning pipeline for predicting news article popularity using approximately 39K samples.

- Data preprocessing and feature engineering.
- Exploratory data analysis and statistical analysis.
- Correlation analysis and hypothesis testing.
- Regression and classification modeling.
- Model evaluation with error analysis and performance comparison.
- Feature impact analysis on news popularity.

**Stack:** Python · Pandas · NumPy · scikit-learn · Statistical Methods

---

### 6. Tadabbur — Arabic Language Technology & Quran Learning

🔗 [GitHub Repository](https://github.com/Ru-1234/Tadabbur)  
🌐 [Live Demo](https://tadabbur-tan-ten.vercel.app/)

A Quran learning and reflection application that explores Arabic word meanings, roots, morphology, and contextual Quranic occurrences through trusted linguistic datasets and sourced information.

- Implements Arabic word and root exploration with contextual meanings.
- Integrates Quranic Arabic Corpus morphology data for root, lemma, and grammatical analysis.
- Supports Arabic words, transliterated spellings, English topic searches, and verse references.
- Implements fuzzy spelling matching and root-based search.
- Provides word-to-root and root-to-occurrence exploration.
- Generates practice questions programmatically from sourced linguistic data.
- Implements spaced repetition using the Leitner system.
- Emphasizes source traceability, data accuracy, and transparent handling of missing or conflicting information.

**Stack:** TypeScript · Next.js · React · Quran Foundation API · Quranic Arabic Corpus · OAuth 2.0 · Vitest

*Note: Tadabbur uses programmatic logic and sourced linguistic datasets rather than generative AI or language models.*

---

### 7. UstaadHub — Cross-Platform Software Development

🔗 [GitHub Repository](https://github.com/CoderMalaika-dotcom/Ustaad-Hub)

Cross-platform service booking application built using .NET MAUI.

- GPS-based service provider discovery.
- Secure booking system with user-provider interaction.
- UI and backend logic implementation.
- Local data storage using SQLite.

**Stack:** C# · .NET MAUI · XAML · SQLite

---

### 8. Rush Hour — Assembly Language Project

🔗 [GitHub Repository](https://github.com/Ru-1234/Rush-Hour-Taxi_assemblyLanguage)

Sliding-block puzzle game implemented in x86 Assembly using Irvine32.

- Low-level memory and register manipulation.
- Game logic implemented without high-level abstractions.
- Performance-conscious control flow design.

**Stack:** x86 Assembly · Irvine32

---

## Technical Stack

| Domain | Technologies |
|---|---|
| Programming | Python, C++, C#, TypeScript, JavaScript, x86 Assembly |
| Machine Learning & AI | PyTorch, scikit-learn, XGBoost, LightGBM, CatBoost |
| NLP & Information Retrieval | multilingual-e5-small, BM25, Reciprocal Rank Fusion, transformers.js |
| Computer Vision | OpenCV, YOLO11, BLIP |
| Explainable AI & Optimization | SHAP, Integrated Gradients, Optuna |
| Data Science | Pandas, NumPy, EDA, Feature Engineering, Regression, Classification, Forecasting |
| Language Technology | Quranic Arabic Corpus, Morphological Analysis, Root-based Search |
| Web Development | Next.js, React, HTML, CSS |
| Software Development | .NET MAUI, XAML, SQLite |
| Research & Writing | LaTeX, IEEE, Springer Nature, Jupyter Notebook |
| Tools & Workflow | Git, GitHub, FFmpeg, MoviePy |

---

## Areas of Interest

- Artificial Intelligence and Machine Learning
- Natural Language Processing and Multilingual AI
- Deep Learning and Computer Vision
- Explainable Artificial Intelligence
- Information Retrieval and Semantic Search
- Predictive Analytics and Data Science
- Applied AI Research

---

## Contact

📬 **Email:** romaisaishaq037@gmail.com

🔗 **GitHub:** [Ru-1234](https://github.com/Ru-1234)

🔗 **LinkedIn:** [romaisa12](https://www.linkedin.com/in/romaisa12)

