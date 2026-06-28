# Julgador — AI Agent for NCM Tax-Classification Auditing

> An AI "judge" that **automatically reviews suspicious tax classifications** and audits existing classifier models over the Brazilian NCM tax code.

## 🌎 Real-world context
Developed as **Data Scientist at AZ Tecnologia**, working at the **Special IT Coordination (COTIN) of the Mato Grosso do Sul State Government**, 2025–2026. The state processes a huge daily volume of invoices and must detect tax fraud; COTIN holds **180M+ products** classified across the 96 NCM chapters, with no efficient way to automatically validate wrong classifications or catch errors in complex cases (a slow, costly manual process).

## 🧠 Approach
- An **AI Agent** combining Machine Learning with an **LLM (Ollama Gemma 2:27B)**.
- **RAG (Retrieval-Augmented Generation)** connected to TensorFlow feeds the agent contextual knowledge for more precise judgments.
- **PySpark + Pandas** to process and analyze 180M+ NCM records.

## 📈 Result
- **~84% average performance** (ranging **75%–99.9%** depending on the fiscal chapter).
- Incorporated into the **State Revenue automatic-labeling pipeline**, helping auditors detect inconsistencies and reducing manual-review time and operational cost.

## 📂 Files
- `slm_ollama_rag.py`, `ollama_slm.py`, `criar_rag_menor.py` — SLM + RAG judging pipeline.
- NCM reference data: `ncm_capitulos.csv`, `ncm_reduzido.csv`.
- Judging samples & results: `amostra_caio*`, `resultados_*`, `tb_grupo_1_julgador.csv`.

## 🛠️ Tech
Python · LLM (Ollama Gemma 2:27B) · RAG · TensorFlow · PySpark · Pandas

---
*Part of [@gwillye](https://github.com/gwillye)'s portfolio. Author: Gabriel Willye — Data Scientist.*
