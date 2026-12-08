# Romaisa

AI student at FAST-NUCES exploring machine learning, computer vision, and applied AI systems through projects.

---

## Projects

### AI-Based Intrusion Detection for Encrypted Network Traffic — Research Project

🔗 GitHub Repository: https://github.com/Ru-1234/AI-Intrusion-Detection-Encrypted-Traffic

Lightweight open-set intrusion detection system for encrypted (TLS/SSH) network flows, written up as a Springer Nature–style research paper.

* Compact MLP encoder (7,092 parameters) with a prototype-based open-set scoring head
* 241K cleaned encrypted-port flows from CIC-IDS-2017 and CSE-CIC-IDS2018, with temporal (not random) splits
* Benchmarked against 7 baselines (Random Forest, XGBoost, Isolation Forest, Mahalanobis, etc.) across closed-set, leave-one-family-out and cross-dataset protocols
* 0.38 ms per flow on a single CPU thread — 21× faster than Random Forest, 3.1× faster than XGBoost
* Cross-dataset recalibration using 1,000 unlabeled benign flows restores ~1% false-positive rate
* Explainable alerts with Integrated Gradients and Expected Gradients

**Stack:** Python · PyTorch · scikit-learn · XGBoost · SHAP · Pandas · NumPy · LaTeX

---

### Air Quality Forecasting — ML Paper Reproduction & Research

🔗 GitHub Repository: https://github.com/Ru-1234/Air-Quality-Forecasting-ML

Reproduction and critical evaluation of a 2025 paper predicting hourly benzene levels on the UCI Air Quality dataset, written up as an IEEE conference-style paper.

* Phase 1: re-implemented 10 regression models, Bayesian optimisation (Optuna), stacking, SHAP and PDP analysis
* Found that benzene is almost an exact function of a single low-cost sensor, explaining the paper's R² = 0.9994
* Phase 2: staged evaluation study moving the model towards realistic deployment one change at a time
* True forecasting (1 h, 6 h, 24 h ahead) vs persistence and seasonal-naive baselines
* Sensor-failure stress tests, fallback model, and seasonal drift with monthly retraining
* Multi-seed results with time-ordered cross-validation

**Stack:** Python · scikit-learn · XGBoost · LightGBM · CatBoost · Optuna · SHAP · Pandas · NumPy · LaTeX

---

### Online News Popularity — ML & Statistical Analysis

🔗 GitHub Repository: https://github.com/Ru-1234/online-news-popularity

Machine learning pipeline for predicting news article virality using ~39K samples.

* Data preprocessing and feature engineering
* Statistical analysis (correlation analysis, t-tests)
* Regression and classification modeling
* Model evaluation with error analysis and performance comparison
* Feature impact analysis on virality prediction

**Stack:** Python · Pandas · NumPy · scikit-learn · Stats methods

---

### Cinematic Intelligence System — OEL AI Lab

🔗 GitHub Repository: https://github.com/Ru-1234/cinematic-intelligence-system

Multimodal AI pipeline for video understanding and cinematic trailer generation.

* YOLO11 detection with ROI darkening on full-length videos
* Feature extraction (motion, brightness, object density, scene cut rate) + Logistic Regression clip classification
* Greedy top-5 clip selection with creepy per-frame effects
* BLIP captioning --> horror NLP transform --> Pillow text overlay
* Coqui TTS narration (pitch shift + reverb + whisper) mixed with programmatic drone/heartbeat music
* FFmpeg final export

**Stack:** Python · YOLO11 · OpenCV · scikit-learn · MoviePy · BLIP · Coqui TTS · Pillow · SciPy · FFmpeg

---

### n8n Automation Collection

🔗 GitHub Repository: https://github.com/Ru-1234/n8n-automation-collection

Event-driven automation system built using APIs, webhooks, and scheduled workflows.

* Automated workflows using n8n
* Integration with Google Sheets, MySQL, Gmail API
* Webhook-based event triggers
* Scheduled task automation (cron-based pipelines)

**Stack:** n8n · REST APIs · MySQL · Google Sheets · OAuth · JavaScript

---

### UstaadHub

🔗 GitHub Repository: https://github.com/CoderMalaika-dotcom/Ustaad-Hub

Cross-platform service booking application built using .NET MAUI.

* GPS-based service provider discovery
* Secure booking system with user-provider interaction
* UI and backend logic implementation
* Local data storage using SQLite

**Stack:** C# · .NET MAUI · XAML · SQLite

---

### Rush Hour (Assembly Project)

🔗 GitHub Repository: https://github.com/Ru-1234/Rush-Hour-Taxi_assemblyLanguage

Sliding-block puzzle game implemented in x86 Assembly (Irvine32).

* Low-level memory and register manipulation
* Game logic implemented without high-level abstractions
* Performance-conscious control flow design

**Stack:** x86 Assembly · Irvine32

---

## Technical Stack

| Domain                | Technologies                                                                         |
| --------------------- | ------------------------------------------------------------------------------------ |
| Programming           | Python, C++, C#, x86 Assembly                                                        |
| Machine Learning & AI | scikit-learn, PyTorch, XGBoost, LightGBM, CatBoost, OpenCV, YOLO11                   |
| Explainability & Tuning | SHAP, Integrated Gradients, Optuna (Bayesian optimisation)                         |
| Data Handling         | Pandas, NumPy                                                                        |
| Data Science          | EDA, Feature Engineering, Regression, Classification, Statistical Testing, Forecasting |
| Automation / Backend  | n8n, REST APIs, Webhooks, Google Sheets, OAuth, Cron jobs                            |
| Software Development  | .NET MAUI, XAML, SQLite                                                              |
| Research & Writing    | LaTeX (IEEE, Springer Nature templates), Jupyter                                     |
| Tools & Workflow      | Git, GitHub                                                                          |

---

## Contact

📬 [romaisaishaq037@gmail.com](mailto:romaisaishaq037@gmail.com)    
🔗 [LinkedIn](https://www.linkedin.com/in/romaisa-b777a4330)    

---
