<div align="center">

<h1>Hey, I'm Dhruv Gor</h1>

### AI Engineer · LLM · RAG · Python Backends

I build retrieval systems and then measure whether they actually work —
chunking and hybrid vector retrieval through to Dockerised, tested FastAPI services with CI.

<br/>

<a href="https://dhruvgor.github.io">
  <img src="https://img.shields.io/badge/▸_VISIT_MY_PORTFOLIO-1946a6?style=for-the-badge&logoColor=white&labelColor=0a0f1c" alt="Visit my portfolio" height="44"/>
</a>
&nbsp;
<a href="mailto:gordhruv7@gmail.com">
  <img src="https://img.shields.io/badge/Email_me-3b82f6?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0a0f1c" alt="Email" height="44"/>
</a>
&nbsp;
<a href="https://www.linkedin.com/in/dhruv-gor-9a92a9386/">
  <img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0a0f1c" alt="LinkedIn" height="44"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Status-Available_immediately-22c55e?style=flat-square" alt="Available"/>
<img src="https://img.shields.io/badge/Right_to_work-UK,_no_sponsorship_needed-1946a6?style=flat-square" alt="Right to work"/>
<img src="https://img.shields.io/badge/Open_to-AI_/_LLM_/_Backend_Engineer-3b82f6?style=flat-square" alt="Open to"/>

</div>

---

## By the numbers

<table align="center">
  <tr>
    <td align="center" width="20%">
      <h3>+21.6%</h3>
      <sub>nDCG@10 over BM25</sub>
    </td>
    <td align="center" width="20%">
      <h3>1,612</h3>
      <sub>expert relevance judgements</sub>
    </td>
    <td align="center" width="20%">
      <h3>1,100</h3>
      <sub>logged detector comparisons</sub>
    </td>
    <td align="center" width="20%">
      <h3>98/100</h3>
      <sub>MSc dissertation</sub>
    </td>
    <td align="center" width="20%">
      <h3>35</h3>
      <sub>tests, green in CI</sub>
    </td>
  </tr>
</table>

---

## Featured projects

### [Retrieval Ablation Lab](https://github.com/Dhruvgor/retrieval-ablation-lab) &nbsp;<sub><img src="https://img.shields.io/badge/Retrieval_·_Evaluation-1946a6?style=flat-square"/></sub>

> Six retrieval configurations measured against each other on the Cranfield collection — BM25, dense, hybrid RRF, pseudo-relevance feedback, HyDE and learning-to-rank reranking — scored on nDCG@10, Recall@10, MRR, MAP and p50 latency.
>
> Hybrid retrieval plus query expansion beat the BM25 baseline by 21.6% (0.394 → 0.479). Re-running the same ablation on a weaker encoder **reversed that conclusion**, so both runs are published side by side.

`+21.6% nDCG@10` · `1,612 judgements` · `FastAPI` · `Docker` · `35 tests in 0.3s` · `GitHub Actions`

---

### [Python Plagiarism Benchmark](https://github.com/Dhruvgor/python-programming-plagiarism) &nbsp;<sub><img src="https://img.shields.io/badge/MSc_Dissertation_·_98%2F100-3b82f6?style=flat-square"/></sub>

> Can plagiarism detectors catch code an LLM rewrote? A 500-program Python benchmark across six variant families, including GPT-4.1 rewrites, with variants admitted only after a parse and I/O-equivalence gate.
>
> JPlag flagged **none** of 50 AI-rewritten programs at a 0.95 threshold (median similarity 0.09) while scoring at ceiling on every rule-based obfuscation. CodeBERT turned out non-discriminative for the task (medians above 0.988 for every family, including the rewrites JPlag rates at 0.09) — it measures topical similarity, not plagiarism. A fourth detector returned degenerate output and is excluded from every comparative claim rather than quietly reported.

`1,100 comparisons` · `4 detectors` · `500 programs` · `dataset + code + logs released`

---

### [CV Job Matcher](https://github.com/Dhruvgor/cv-job-matcher) &nbsp;<sub><img src="https://img.shields.io/badge/Full_stack_LLM-22c55e?style=flat-square"/></sub>

> Upload a CV, get live job listings retrieved through Gemini 2.5 Flash with Google Search grounding, each scored for fit, and download a tailored CV as a PDF. Bring-your-own-key, so there is no shared quota or hosting API cost.

`FastAPI` · `React 18 + TypeScript` · `Gemini 2.5 Flash` · `JWT + bcrypt` · `Docker`

---

### [PCOS Detection](https://github.com/Dhruvgor/pcos-detection) &nbsp;<sub><img src="https://img.shields.io/badge/ML_·_Healthcare-fbbf24?style=flat-square&logoColor=black"/></sub>

> Logistic Regression, Random Forest and XGBoost benchmarked on a 541-record clinical dataset, packaged with saved artefacts and evaluation reports for repeatable inference.

`94.5% accuracy` · `0.952 ROC-AUC` · `0.944 weighted F1`

---

## Tech stack

<div align="center">

**LLM &amp; retrieval**
<br/>
<img src="https://img.shields.io/badge/RAG-1946a6?style=flat-square"/> <img src="https://img.shields.io/badge/FAISS-0066cc?style=flat-square"/> <img src="https://img.shields.io/badge/Sentence_Transformers-fbbf24?style=flat-square&logoColor=black"/> <img src="https://img.shields.io/badge/BM25_·_RRF_·_PRF_·_HyDE-1946a6?style=flat-square"/> <img src="https://img.shields.io/badge/nDCG_·_MRR_·_MAP-3b82f6?style=flat-square"/>

**Python &amp; backend**
<br/>
<img src="https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/> <img src="https://img.shields.io/badge/Pydantic-e92063?style=flat-square&logo=pydantic&logoColor=white"/> <img src="https://img.shields.io/badge/pytest-0a9edc?style=flat-square&logo=pytest&logoColor=white"/>

**Machine learning**
<br/>
<img src="https://img.shields.io/badge/scikit--learn-f7931e?style=flat-square&logo=scikit-learn&logoColor=white"/> <img src="https://img.shields.io/badge/XGBoost-006fb8?style=flat-square"/> <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>

**Models &amp; APIs**
<br/>
<img src="https://img.shields.io/badge/Google_Gemini-4285f4?style=flat-square&logo=google&logoColor=white"/> <img src="https://img.shields.io/badge/OpenAI_GPT--4.1-412991?style=flat-square&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/CodeBERT-1946a6?style=flat-square"/> <img src="https://img.shields.io/badge/Hugging_Face-fbbf24?style=flat-square&logo=huggingface&logoColor=black"/>

**Deployment &amp; data**
<br/>
<img src="https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088ff?style=flat-square&logo=github-actions&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479a1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/SQLite-003b57?style=flat-square&logo=sqlite&logoColor=white"/> <img src="https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black"/>

**Computer vision**
<br/>
<img src="https://img.shields.io/badge/YOLOv8-00ffff?style=flat-square&logoColor=black"/> <img src="https://img.shields.io/badge/OpenCV-5c3ee8?style=flat-square&logo=opencv&logoColor=white"/> <img src="https://img.shields.io/badge/MediaPipe-0097a7?style=flat-square"/>

</div>

---

## Education

| Programme | Institution | Period |
|---|---|---|
| **MSc Artificial Intelligence** | Heriot-Watt University, Edinburgh | Sept 2024 — Dec 2025 |
| **BTech Computer Science (AI/ML)** | Silver Oak University, Ahmedabad | Aug 2020 — Jul 2024 |

---

<div align="center">

### Let's build something

<a href="https://dhruvgor.github.io">
  <img src="https://img.shields.io/badge/▸_OPEN_FULL_PORTFOLIO-1946a6?style=for-the-badge&logoColor=white&labelColor=0a0f1c" alt="Open full portfolio" height="44"/>
</a>

</div>
