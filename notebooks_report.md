# One Brain, Many Hats: Notebooks Report
---

## 01. Data Processing & Formatting
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1gKBUBB1iI7U9y5c6wcoHmIT9zkgVIBBt?usp=sharing)
* **Summary:** Processed datasets and uploaded them to Google Drive formatted into the standard chat schema (`system`, `user`, `assistant`).

## 02. Base Model Predictions (Qwen 2.5-3B)
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1unLoER5neUL8n79KgbC92ISgNcyaiZCp?usp=sharing)
* **Summary:** Generated baseline predictions using the base `Qwen 2.5-3B` model. Results saved with fields: `user`, `input`, `ground_truth`, and `prediction`.

## 03. Baseline Evaluation
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1ziA2tLY5n6Zx2Sx07A_YReK7kyqNPo13?usp=sharing)
* **Summary:** Evaluated base model predictions across the three target fields:
  1. **Math:** Exact match
  2. **Event Extraction:** Structured extraction metrics
  3. **General / Open-ended:** LLM-as-a-Judge

## 04. Mixed LoRA Adapter Training
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1stCT-zbYTg-e-AD40_lOmbbS5vmuH-t3?usp=sharing)
* **Summary:** Sampled training examples from each field, combined them into a mixed dataset, and trained a single LoRA adapter.

## 05. Mixed LoRA Predictions
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1m6Inz29c7Oa6eOwcQzjL80sViibelB1d?usp=sharing)
* **Summary:** Used the mixed LoRA trained model to generate predictions across all 3 fields.

## 06. Mixed LoRA Evaluation
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1DPHlSfXBvDsGuSo71YIjnkKRzHEMh0lg?usp=sharing)
* **Summary:** Evaluated the mixed LoRA predictions across all 3 fields using the same evaluation functions established in step 03.

## 07. Specialized LoRA Adapters Training (3 Adapters)
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1Qi8qc8AfYZIXJ-5DduGKLDZh3ZR7oKPI?usp=sharing)
* **Summary:** Trained 3 separate, specialized LoRA adapters—one dedicated adapter per individual dataset.

## 08. Specialized Adapters Predictions
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1H5ZsFnJn_SQxxxpPtCjUKeBSsr2CJsr4?usp=sharing)
* **Summary:** Generated test set predictions for each field using its respective specialized LoRA adapter.

## 09. Specialized Adapters Evaluation
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1K-Ss9M3GVR3tEp4mj0PKw_aXwrM_k-0B?usp=sharing)
* **Summary:** Evaluated all 3 fields predictions from the specialized adapters using the same evaluation functions from step 03.

## 10. Router Dataset Preparation 
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1Ewdp5wWCtf0P7r1OvZ05wZaOrJ-3N2pV?usp=sharing)
* **Summary:** Collected an extra **400 examples** from Databricks to serve as a general class so the router does not misclassify out-of-domain queries.

## 11. Embedding Generation & Router Training
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1W0YBuKqnzqmEOIo_10C4kjLO2QC8Fb8V?usp=sharing)
* **Summary:**
  * Combined **1,000 examples from each field** alongside the **400 general conversation examples**.
  * Converted all texts into vector embeddings using `all-MiniLM-L6-v2`.
  * Labeled data into classes (`math`, `event`, `general`, `sql`.).
  * Trained a **Logistic Regression** classifier to predict the target label for incoming queries(converted to vector using `all-MiniLM-L6-v2`).

## 12. Latency Comparison
* **Colab Link:** [Open in Google Colab](https://colab.research.google.com/drive/1vttLtZH13ZPD_YnTuJObovnTf2BI9-X0?usp=sharing)
* **Summary:** Benchmarked and compared inference latency across all three approaches:
  1. **Base Model** (`Qwen 2.5-3B`)
  2. **Mixed LoRA**
  3. **Routing + Specialized Adapter Prediction**

---

