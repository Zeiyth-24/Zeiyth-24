<img src="assets/ai-ml.webp" width="100%" alt="Zufar Ahmad Maulidy · AI/ML Engineering">

I study Computer Science at **Universitas Pendidikan Indonesia**. I build language and vision systems in Python and PyTorch. I’m especially interested in how much accuracy a model gains from extra context and what that costs in latency.

I’m looking for **AI/ML engineering, data science and software engineering internships**.

[LinkedIn](https://www.linkedin.com/in/zufarahmad/) · [Email](mailto:zam484068@gmail.com) · [Repositories](https://github.com/Zeiyth-24?tab=repositories)

## Selected projects

### [GeoEcon-Agent v2](https://github.com/Zeiyth-24/geoecon-agent)

I built a local research assistant for trade policy questions in Indonesian and English. Nine agents work together to find treaty provisions, check exceptions and link each claim to a source.

In 16 test scenarios, the full system scored **90.63% on factual correctness**. Standalone Qwen2.5-7B without the reference dataset scored 51.04%. The full system took 40 seconds per answer on average, compared with 13 seconds for the baseline.

### [DermaTriage](https://github.com/Zeiyth-24/isic2024-modern-cnn-vit)

I tested whether comparing lesions from the same patient improves classification. Across **401,059 images** from ISIC 2024, adding clinical metadata and patient-relative features raised partial AUC from **0.1636 to 0.1757** at ≥80% sensitivity. I kept each patient’s images in a single validation fold.

For the [browser demo](https://dermatriage.vercel.app) and [offline Android app](https://github.com/Zeiyth-24/isic2024-modern-cnn-vit#dermatriage-android-v05), I used a smaller, image-only MobileNetV4 model. Both are research prototypes for non-clinical use.

## More engineering work

| Repository | What I built or tested |
| :--- | :--- |
| [ThoraxAI](https://github.com/Zeiyth-24/thoraxai-cxr-diagnostic) | Trained DenseNet-121 to identify 14 chest X-ray findings. Mean ROC-AUC reached 0.8326 with no patients shared between training and validation. |
| [Indonesian NLP](https://github.com/Zeiyth-24/indo-cyberbullying-architecture-benchmark) | Compared seven models for cyberbullying detection. IndoBERT scored 0.9186 F1 but still missed subtle sarcasm. |
| [Telco churn](https://github.com/Zeiyth-24/telco-churn-risk-engine) | Calibrated a PyTorch model with Platt scaling, reducing its Brier score from 0.1661 to 0.1380. |
| [Indonesian Wikipedia](https://github.com/Zeiyth-24/idwiki-ngram-lm-from-scratch) | Built an n-gram language model from scratch in Python using 135.7 million training tokens. |
| [Alumni donations](https://github.com/Zeiyth-24/alumni-donation-automation) | Automated bank notification reconciliation in Google Sheets with separate donor and administrator views. |
| [Library clearance](https://github.com/Zeiyth-24/library-clearance-automation) | Automated PDF generation, concurrent letter numbering and QR verification for FPMIPA UPI. |
| [QRIS architecture](https://github.com/Zeiyth-24/qris-dynamic-injection-compliance-adr) | Documented the security risks that kept a payment prototype out of production. |

## Technical experience

I facilitated **Google Cloud Codelabs for 280+ participants**, helping them build multi-agent workflows and debug API configuration and deployment errors.

<details>
<summary>Tools and frameworks</summary>

<img src="assets/toolkit.svg" width="100%" alt="Python, PyTorch, Hugging Face Transformers, SQL, ONNX and Google Cloud">

- **Machine learning** · scikit-learn, OpenCV, CatBoost, LightGBM, XGBoost, SHAP, Grad-CAM
- **Language systems** · QLoRA, Ollama, Qdrant, BM25, MCP
- **Data** · R, DuckDB, NumPy, pandas, Looker Studio
- **Software development** · Git, Linux, Java, JavaScript, Streamlit, Google Apps Script

</details>
