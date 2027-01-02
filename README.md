# Mohith GR

CS & Data Science undergraduate (**Class of 2029**) — Scaler School of Technology (Bengaluru) & IIT Madras (BS Data Science).

[![Portfolio](https://img.shields.io/badge/Portfolio-161b22?style=flat-square&logo=googlechrome&logoColor=c9d1d9)](https://gr-0x076.github.io/portfolio/)&nbsp;&nbsp;[![Resume PDF](https://img.shields.io/badge/Resume_PDF-161b22?style=flat-square&logo=adobeacrobatreader&logoColor=c9d1d9)](https://gr-0x076.github.io/portfolio/Mohith_GR_Resume.pdf)&nbsp;&nbsp;[![Work Journal](https://img.shields.io/badge/Work_Journal-161b22?style=flat-square&logo=github&logoColor=c9d1d9)](https://github.com/gr-0x076/work-journal)&nbsp;&nbsp;[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=linkedin&logoColor=c9d1d9)](https://www.linkedin.com/in/mohith-gr-b25a6a34b/)&nbsp;&nbsp;[![Email](https://img.shields.io/badge/Email-161b22?style=flat-square&logo=gmail&logoColor=c9d1d9)](mailto:grmohith06@gmail.com)

Open for **2027 internships** in Applied AI/ML or Software/Backend Engineering (remote alongside college, or Bengaluru full-time).

---

### Open-Source Contributions

**3 merged PRs in SciPy and statsmodels fixing out-of-bounds reads and numerical edge cases** (credited in the SciPy `v2.0.0rc1` author list), plus 3 more in review across Matplotlib, SciPy, and seaborn. Debugging notes and reviews live in [`work-journal`](https://github.com/gr-0x076/work-journal/tree/main/open-source).

| Repository | PR | Area | Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26674](https://github.com/scipy/scipy/pull/26674) | `ndimage` (C macro) | Fixed an offset calculation in `NI_FILTER_GOTO` causing out-of-bounds reads | `merged` |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26540](https://github.com/scipy/scipy/pull/26540) | `spatial.distance` | Added matrix shape validation in `mahalanobis` to prevent buffer over-reads | `merged` |
| [`statsmodels/statsmodels`](https://github.com/statsmodels/statsmodels) | [#10704](https://github.com/statsmodels/statsmodels/pull/10704) | `stats.gof` | Used `scipy.special.xlogy` in `powerdiscrepancy` to handle zero counts cleanly | `merged` |
| [`matplotlib/matplotlib`](https://github.com/matplotlib/matplotlib) | [#32900](https://github.com/matplotlib/matplotlib/pull/32900) | `scale` / `ticker` | Clamped logit autoscale limits below `1.0` via `nextafter` to avoid `OverflowError` | `in review` |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26868](https://github.com/scipy/scipy/pull/26868) | `stats` | Factored out extrema scale factor in `stats.pmean` to prevent overflow/underflow | `in review` |
| [`mwaskom/seaborn`](https://github.com/mwaskom/seaborn) | [#4040](https://github.com/mwaskom/seaborn/pull/4040) | `_base` | Fixed duplicate-index alignment producing phantom points in `comp_data` | `in review` |

---

### Selected Projects

Focused on finished, verifiable builds across ML, retrieval, backend systems, and tooling:

| Project | Stack | Key Result / Proof |
| :--- | :--- | :--- |
| **[Cassava Leaf Disease](https://github.com/gr-0x076/cassava-leaf-disease)** | PyTorch · ConvNeXt-Tiny · `bf16` AMP | **0.8875 private / 0.8855 public LB** on Kaggle (21.4K images); 89.50% local w/ 4× TTA, up from 0.56 V1 after SHA-256 checkpoint & loss audit. |
| **[ContextMesh](https://github.com/gr-0x076/multimodal_rag)** | Python · `faster-whisper` · OpenCV · BM25 + MiniLM · SigLIP · Groq | Multimodal RAG over video, audio, PDFs & diagrams (**28 commits**, `50` test functions): **0.950 R@5** (29-node dev set), SigLIP visual R@5 `0.50 → 1.00` (fixture), **10/10** unanswerable recall (live Layer-2, `0/4` false abstentions), fail-closed claim verifier (`66`-case author-curated eval). |
| **[Examination Management Portal](https://github.com/gr-0x076/work-journal/blob/main/projects/exam-management-portal.md)** *(case study; private repo)* | Python · Flask · SQLAlchemy · SQLite | Solo 4,945-LOC full-stack app: **43 routes** across 4 blueprints, **10 ORM models**, 3-role RBAC with approval/deactivation gating, OpenAPI 3.0.3 spec, and server-side booking/rubric invariants. |
| **[Custom POSIX Shell](https://github.com/gr-0x076/gr-0x076-codecrafters-shell-java)** | Java 17 | 934-LOC Unix shell (**69 commits**): built-ins, multi-stage pipelines, stdout/stderr redirections, background job reaping, and LCP tab completion. |
| **[Pulse Incident Engine](https://github.com/gr-0x076/pulse-incident-engine)** · [live](https://pulse-incident-engine.vercel.app) | Node.js · Express · React · Socket.IO | Deployed real-time incident command center (**33 commits**): 7-state guarded finite state machine, SHA-256 alert deduplication, and 4-tier RBAC. |

<details>
<summary>More projects & early work</summary>

- **[Intent-Based-Recommendation-System](https://github.com/gr-0x076/Intent-Based-Recommendation-System)** *(in progress, Phases 0–2)* — Session recommender on Coveo SIGIR eCom 2021 (36M+ events, `<300MB` RAM sampler; `ItemCF 0.1440 MRR@20` vs `GRU4Rec 0.1161` on `N=24,968`).
- **[Enterprise Assistant](https://github.com/gr-0x076/enterprise-assistant)** *(minimal single-PDF baseline)* — Hybrid BM25 + MiniLM RRF over a 62-page handbook: `Recall@5 0.364, MRR@5 0.245` (ties BM25), `5/5` unanswerable abstained (`0.40` cutoff, `n=16`), citation checks, `8` tests.
- **[Machine-Learning-Algorithms-from-Scratch](https://github.com/gr-0x076/Machine-Learning-Algorithms-from-Scratch)** — NumPy implementations of linear, Ridge, and Lasso regression.
- **[ProofGraph](https://github.com/gr-0x076/proofgraph)** *(hackathon prototype)* — Audits whether web URLs cited by LLMs support claimed facts.
- **[IncidentLens](https://github.com/gr-0x076/incidentlens)** *(hackathon prototype)* — Explores agent memory over past SRE post-mortems.
- **[sms-spam-classifier](https://github.com/gr-0x076/sms-spam-classifier)** & **[titanic-kaggle](https://github.com/gr-0x076/titanic-kaggle)** — Early Python & ML first steps.

</details>

---

### Now

```text
focus      →  SciPy/stats OSS, two-stage session recommender (LightGBM + ItemCF), daily DSA & SQL
stack      →  Python · PyTorch · scikit-learn · SQL · Java · Node.js · React · C · Linux
portfolio  →  https://gr-0x076.github.io/portfolio/
resume     →  https://gr-0x076.github.io/portfolio/Mohith_GR_Resume.pdf
notes      →  https://github.com/gr-0x076/work-journal
```

<sub>Always open to feedback, bug reports, or code reviews.</sub>
