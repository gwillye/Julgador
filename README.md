# Julgador: an AI agent that audits NCM tax classifications

Julgador (Portuguese for "judge") is an AI agent that automatically reviews suspicious tax classifications and audits the output of existing classifier models against the Brazilian NCM tax code.

## What it does

Brazil classifies every traded product under the NCM (Nomenclatura Comum do Mercosul), a code split into 96 fiscal chapters. Getting that code right matters for tax collection, and getting it wrong, on purpose or by mistake, is a common source of fraud and revenue loss.

I built Julgador while working as a data scientist for a state tax authority, between 2025 and 2026. The authority processes a very large daily volume of invoices and holds more than 180 million products already classified across those 96 chapters. The problem was that there was no efficient way to validate wrong classifications automatically or to catch errors in the harder cases. Doing it by hand is slow and expensive, so most of it simply did not get checked.

The idea behind Julgador is to act as a second opinion. Instead of classifying products from scratch, it judges classifications that already exist, flags the ones that look inconsistent, and gives auditors a shortlist worth their attention.

## How it works

Julgador is an AI agent that combines machine learning with a large language model. The pieces:

- An LLM running locally through Ollama (Gemma 2:27B) does the actual reasoning about whether a classification fits.
- A RAG (Retrieval-Augmented Generation) layer, connected to a TensorFlow model, feeds the agent contextual knowledge about each NCM chapter so its judgments are grounded rather than generic.
- PySpark and Pandas handle the data side, processing and analyzing the full 180M+ record base.

The judging pipeline lives in `slm_ollama_rag.py`, `ollama_slm.py`, and `criar_rag_menor.py` (the SLM plus RAG judging flow). NCM reference data sits in `ncm_capitulos.csv` and `ncm_reduzido.csv`. Judging samples and outputs are under `amostra_caio*`, `resultados_*`, and `tb_grupo_1_julgador.csv`.

## Results

On average the agent reaches about 84% performance, ranging from roughly 75% up to 99.9% depending on the fiscal chapter (some chapters are far cleaner and more predictable than others).

It was incorporated into the automatic-labeling pipeline at the revenue authority, where it helps auditors spot inconsistencies and cuts down both manual-review time and operational cost.

## Tech

Python, an LLM via Ollama (Gemma 2:27B), RAG, TensorFlow, PySpark, and Pandas.

---

Part of [@gwillye](https://github.com/gwillye)'s portfolio. Author: Gabriel Willye, Data Scientist.
