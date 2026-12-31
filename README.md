# Hi, I'm Mohith

[![Work Journal](https://img.shields.io/badge/Work_Journal-161b22?style=flat-square&logo=github&logoColor=c9d1d9)](https://github.com/gr-0x076/work-journal)&nbsp;&nbsp;[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=linkedin&logoColor=c9d1d9)](https://www.linkedin.com/in/mohith-gr-b25a6a34b/)&nbsp;&nbsp;[![Email](https://img.shields.io/badge/Email-161b22?style=flat-square&logo=gmail&logoColor=c9d1d9)](mailto:grmohith06@gmail.com)

<br/>

<a href="https://github.com/gr-0x076">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=15&duration=3200&pause=1100&color=58A6FF&center=false&vCenter=true&width=580&lines=CS+student+%40+Scaler+School+of+Technology+%7C+BS+%40+IIT+Madras;Contributing+to+SciPy%2C+Matplotlib+%26+statsmodels;Learning+ML%2C+systems%2C+and+open+source+by+building" alt="Typing SVG" />
</a>

I'm an undergraduate student learning machine learning, Python/C internals, and software engineering — mostly by reading real codebases, debugging issues, and keeping honest notes in my [**Work Journal**](https://github.com/gr-0x076/work-journal).

---

### Open-Source Contributions

A few fixes and investigations I've worked on with maintainers (notes and writeups in [`work-journal`](https://github.com/gr-0x076/work-journal)):

| Repository | PR | Area | Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26674](https://github.com/scipy/scipy/pull/26674) | `ndimage` (C macro) | Fixed an offset calculation in `NI_FILTER_GOTO` causing out-of-bounds reads | `merged` |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26540](https://github.com/scipy/scipy/pull/26540) | `spatial.distance` | Added matrix shape validation in `mahalanobis` to prevent buffer over-reads | `merged` |
| [`statsmodels/statsmodels`](https://github.com/statsmodels/statsmodels) | [#10704](https://github.com/statsmodels/statsmodels/pull/10704) | `stats.gof` | Used `scipy.special.xlogy` in `powerdiscrepancy` to handle zero counts cleanly | `merged` |
| [`matplotlib/matplotlib`](https://github.com/matplotlib/matplotlib) | [#32900](https://github.com/matplotlib/matplotlib/pull/32900) | `scale` / `ticker` | Clamped logit autoscale limits below `1.0` via `nextafter` to avoid `OverflowError` | `in review` |
| [`scipy/scipy`](https://github.com/scipy/scipy) | [#26868](https://github.com/scipy/scipy/pull/26868) | `stats` | Factored out extrema scale factor in `stats.pmean` to prevent overflow/underflow | `in review` |
| [`mwaskom/seaborn`](https://github.com/mwaskom/seaborn) | [#4040](https://github.com/mwaskom/seaborn/pull/4040) | `_base` | Fixed duplicate-index alignment producing phantom points in `comp_data` | `in review` |

<details>
<summary>Earlier exploratory PRs</summary>

| Repository | PR | Area | Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| [`arviz-devs/preliz`](https://github.com/arviz-devs/preliz) | [#742](https://github.com/arviz-devs/preliz/pull/742) | `distributions` | Explored PD-preserving `cov` and `tau` sliders in `MvNormal.plot_interactive` | `closed` |

</details>

---

### Selected Projects

| Project | Stack | Description |
| :--- | :--- | :--- |
| **[Cassava Leaf Disease](https://github.com/gr-0x076/cassava-leaf-disease)** | Python · PyTorch · ConvNeXt-Tiny | End-to-end training & offline Kaggle inference on 21.4K field images (0.8875 private / 0.8855 public LB; 89.5% local with 4× TTA). |
| **[Enterprise Assistant](https://github.com/gr-0x076/enterprise-assistant)** | Python · BM25 · MiniLM · Groq · Streamlit | Grounded policy Q&A over a 62-page handbook using hybrid RRF retrieval, `[p. X]` citation checks, cosine abstention, and offline eval. |
| **[ContextMesh](https://github.com/gr-0x076/multimodal_rag)** | Python · BM25 · MiniLM · SigLIP · Whisper · Groq | Multimodal RAG over video, audio, PDFs, and diagrams with scene-change keyframes, two-layer abstention, citation checks, and modality ablation (starter fixture). |
| **[ProofGraph](https://github.com/gr-0x076/proofgraph)** | Python · Playwright · NetworkX | Checks whether web sources cited by LLMs actually support the claimed facts. |
| **[IncidentLens](https://github.com/gr-0x076/incidentlens)** | Python · FastAPI · Hindsight · Groq | Explores agent memory for recalling past post-mortems during incident triage. |
| **[Pulse Incident Engine](https://github.com/gr-0x076/pulse-incident-engine)** | Node.js · Express · React · Socket.IO | Real-time incident dashboard with state transitions and alert deduplication. |

<details>
<summary>Learning exercises & earlier projects</summary>

- **[Machine-Learning-Algorithms-from-Scratch](https://github.com/gr-0x076/Machine-Learning-Algorithms-from-Scratch)** — NumPy implementations of linear, Ridge, and Lasso coordinate descent regression.
- **[Intent-Based-Recommendation-System](https://github.com/gr-0x076/Intent-Based-Recommendation-System)** — Work-in-progress PyTorch session recommender.
- **[gr-0x076-codecrafters-shell-java](https://github.com/gr-0x076/gr-0x076-codecrafters-shell-java)** — Small POSIX shell built in Java (built-ins, `PATH`, quoting, redirection).
- **[sms-spam-classifier](https://github.com/gr-0x076/sms-spam-classifier)** & **[titanic-kaggle](https://github.com/gr-0x076/titanic-kaggle)** — Early Python & ML first steps.

</details>

---

### Now

```text
learning   →  evaluation harnesses, retrieval, PyTorch, and core DSA/SQL
reading    →  open-source numerical Python codebases & maintainer reviews
stack      →  Python · PyTorch · scikit-learn · SQL · FastAPI · Java · C · Linux
notes      →  github.com/gr-0x076/work-journal
```

<sub>Always happy to learn from feedback, bug reports, or code reviews.</sub>
