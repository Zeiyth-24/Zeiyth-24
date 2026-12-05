# Hi, I'm Zufar Ahmad Maulidy

Computer Science student at **Universitas Pendidikan Indonesia (UPI)** focused on **AI/ML Engineering**, building deep learning, multimodal computer vision, LLM/multi-agent NLP, and data engineering systems with an emphasis on **leakage-free evaluation, error analysis, probability calibration, and efficiency-accuracy trade-offs**.

Currently open to **AI/ML Engineer, Data Science, and Software Engineering Internships**.

---

## Featured AI/ML & LLM Projects

| Project | Domain | Core Stack | Key Verified Results |
| :--- | :--- | :--- | :--- |
| **[GeoEcon-Agent: Multi-Agent Trade Intelligence](https://github.com/Zeiyth-24/geoecon-agent)** | Multi-Agent NLP, Hybrid RAG, MCP & QLoRA | Python, Qwen2.5-3B QLoRA, Qdrant (BGE + BM25), MCP, DuckDB, Streamlit | **90.99% Macro-F1** (+62.61 vs base on 660 anti-leakage WTO docs, 0.96% params); local 3B QLoRA hit **92.27% Macro-F1 at 985 ms (3.6× faster than cloud prompting)**; **80% Multi-Agent win rate** vs single-agent baseline (4.60 vs 3.60 faithfulness) |
| **[ISIC 2024 SLICE-3D Multimodal Skin Cancer Detection](https://github.com/Zeiyth-24/isic2024-modern-cnn-vit)** ([Live ONNX Demo](https://dermatriage-isic24.netlify.app)) | Medical CV, ViT vs CNN & Multimodal GBDT | PyTorch (`timm`), EVA02, ConvNeXt, EfficientNetV2, CatBoost, LightGBM, SHAP, ONNX Web | **0.1757 pAUC@80% / 0.9706 AUROC** across **401,059 images** (5-fold patient-grouped OOF + 8× TTA + Ugly Duckling features; **97.02% Spec@TPR80**, isotonic Brier `0.00091`) + zero-server **9.5 MB MobileNetV4 ONNX + Live CAM** PWA |
| **[ThoraxAI: Multi-Label Chest X-Ray Diagnostic Engine](https://github.com/Zeiyth-24/thoraxai-cxr-diagnostic)** | Medical Computer Vision & XAI | PyTorch, DenseNet-121, OpenCV, Grad-CAM, Gradio | **0.8326 Mean ROC-AUC** across 14 pathologies on **112,120 NIH images** (patient-aware split, zero overlap) + zero-shot multi-scale resolution study (`21.28 ms/img`) |
| **[Indonesian Cyberbullying & FAQ Benchmark](https://github.com/Zeiyth-24/indo-cyberbullying-architecture-benchmark)** | Applied NLP & Transformers | PyTorch, Hugging Face (IndoBERT), Keras (RNN/LSTM/Bi-LSTM) | **IndoBERT F1 0.9186** vs. Bi-LSTM `0.8807` vs. LSTM `0.8668` vs. SimpleRNN `0.8509` + token-by-token hidden-state trap, sarcasm stress test, & FAQ Retrieval (**ROUGE-1 0.9630**) |
| **[Telco Customer Churn Risk Engine](https://github.com/Zeiyth-24/telco-churn-risk-engine)** | Tabular ML & Calibration | R (`tidyverse`, `ggplot2`), PyTorch MLP, scikit-learn | Chi-Square, Mann-Whitney & IV tests + Classical vs. MLP benchmark (**63.87% F1**, **84.21% ROC-AUC**) + **Platt Calibration** (Brier `0.1661 -> 0.1380`) & 3 Risk Zones |
| **[Indonesian Wikipedia N-Gram Language Model](https://github.com/Zeiyth-24/idwiki-ngram-lm-from-scratch)** | Statistical NLP (From Scratch) | Pure Python, Streaming XML, Integer Hashing | **100% Indonesian Wikipedia dump** (670,729 articles, **135.7M tokens**), 99.88% sparsity, Test Perplexity cut from `inf` -> `1,608` (Add-1) -> `404.48` (Kneser-Ney) -> **353.86** (Trigram Interpolation) |

---

## Systems, Security & Data Engineering Projects

| Project | Domain | Highlights |
| :--- | :--- | :--- |
| **[EMVCo/QRIS Dynamic Injection & Compliance ADR](https://github.com/Zeiyth-24/qris-dynamic-injection-compliance-adr)** | Payment Security & Data Governance | EMVCo MPM TLV & CRC-16 threat model, Bank Indonesia compliance audit (`PADG/PBI/UU PDP/UU ITE`), SNAP BI blueprint, and sanitized sandbox app |
| **[Alumni Donation Automation Platform](https://github.com/Zeiyth-24/alumni-donation-automation)** | Serverless Data & Transparency | Governance-first multi-bank & Gmail mutation ledger, dual-site isolation, UU PDP PII masking, and Looker Studio BI |
| **[Library Clearance Letter Automation (FPMIPA UPI)](https://github.com/Zeiyth-24/library-clearance-automation)** | Workflow Automation & Auth | `@upi.edu` Google Identity Services auth, `LockService` concurrency-safe numbering, automated PDF generation, and public QR verification portal |

---

## Technical Stack

- **AI, Deep Learning & LLMs:** Python, PyTorch (`timm`, Grad-CAM), Hugging Face Transformers, Unsloth / QLoRA (PEFT), Ollama / GGUF, ONNX Runtime Web, Qdrant Hybrid Search (BGE + BM25), MCP, scikit-learn, CatBoost, LightGBM, XGBoost, SHAP, OpenCV
- **Data & Analytics:** R (`tidyverse`, `ggplot2`), SQL, DuckDB, NumPy, Pandas, Statistical Hypothesis Testing, Probability Calibration, Looker Studio
- **Cloud & Engineering:** Google Cloud Platform (GCP), Streamlit, Git/GitHub, Linux, Java (OOP/MVP), JavaScript, Google Apps Script, Netlify
- **Visual Communication:** Adobe Photoshop, Premiere Pro, Technical Architecture Diagramming & Data Storytelling

---

## Beyond Code
- **Technical Facilitator — Google Cloud Developer Festival Bandung:** Facilitating hands-on Google Cloud Codelabs and live-debugging AI & multi-agent workflows for 280+ attendees.
- **Leadership & Visual Design:** Led on-site operations in Banda Neira with Global Youth Ambassador and managed visual design campaigns across youth/social organizations for 1.5+ years.

---

## Connect
- **LinkedIn:** [linkedin.com/in/zufarahmad](https://www.linkedin.com/in/zufarahmad/)
- **Email:** [zam484068@gmail.com](mailto:zam484068@gmail.com)
- **Location:** Bandung, Indonesia
