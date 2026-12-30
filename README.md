# Mohith GR

[![Work Journal](https://img.shields.io/badge/Work_Journal-161b22?style=for-the-badge&logo=github&logoColor=58a6ff)](https://github.com/gr-0x076/work-journal)&nbsp;&nbsp;&nbsp;[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=0a66c2)](https://www.linkedin.com/in/mohith-gr-b25a6a34b/)&nbsp;&nbsp;&nbsp;[![Email](https://img.shields.io/badge/Email-161b22?style=for-the-badge&logo=gmail&logoColor=ea4335)](mailto:grmohith06@gmail.com)

<br/>

<a href="https://github.com/gr-0x076">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=16&duration=3000&pause=1000&color=58A6FF&center=false&vCenter=true&width=580&lines=CS+%40+Scaler+School+of+Technology+%7C+BS+%40+IIT+Madras;Contributing+to+SciPy%2C+Matplotlib+%26+statsmodels;Learning+by+building+and+debugging" alt="Typing SVG" />
</a>

---

### Open-Source Contributions

I document what I learn from each bug fix, numerical problem, and maintainer review in my [**Work Journal**](https://github.com/gr-0x076/work-journal).

| Repository | PR | Subsystem | What I Fixed | Status |
| :--- | :---: | :--- | :--- | :---: |
| **[`matplotlib/matplotlib`](https://github.com/matplotlib/matplotlib)** | [#32900](https://github.com/matplotlib/matplotlib/pull/32900) | `scale` / `ticker` (`LogitScale`, `LogitLocator`) | Clamped logit autoscale limits strictly below `1.0` via `nextafter` to prevent `OverflowError` | `IN REVIEW` 🚀 |
| **[`arviz-devs/preliz`](https://github.com/arviz-devs/preliz)** | [#742](https://github.com/arviz-devs/preliz/pull/742) | `distributions` (`MvNormal.plot_interactive`) | Explored PD-preserving covariance (`cov`) and precision (`tau`) sliders | `CLOSED` |
| **[`scipy/scipy`](https://github.com/scipy/scipy)** | [#26868](https://github.com/scipy/scipy/pull/26868) | `stats` (`stats.pmean`) | Prevent intermediate overflow/underflow by factoring out extrema scale factor | `IN REVIEW` 🚀 |
| **[`scipy/scipy`](https://github.com/scipy/scipy)** | [#26674](https://github.com/scipy/scipy/pull/26674) | `ndimage` C Macro (`NI_FILTER_GOTO`) | Fixed offset calculation that caused out-of-bounds filter reads | `MERGED` ✅ |
| **[`scipy/scipy`](https://github.com/scipy/scipy)** | [#26540](https://github.com/scipy/scipy/pull/26540) | `spatial.distance` (`mahalanobis`) | Added matrix shape checks to prevent C buffer over-reads | `MERGED` ✅ |
| **[`statsmodels`](https://github.com/statsmodels/statsmodels)** | [#10704](https://github.com/statsmodels/statsmodels/pull/10704) | `stats.gof` (`powerdiscrepancy`) | Used `scipy.special.xlogy` to prevent zero counts producing `NaN` | `MERGED` ✅ |
| **[`mwaskom/seaborn`](https://github.com/mwaskom/seaborn)** | [#4040](https://github.com/mwaskom/seaborn/pull/4040) | `_base` (`comp_data`) | Fixed phantom point plotting caused by duplicate index alignment | `IN REVIEW` 🚀 |

---

### Projects

Projects I've built to explore backend development, ML concepts, and practical software engineering:

| Project | Technologies | What it does |
| :--- | :--- | :--- |
| **[ProofGraph](https://github.com/gr-0x076/proofgraph)** | Python · Playwright · NetworkX | Checks if web sources cited by LLMs actually contain the claimed facts. |
| **[IncidentLens](https://github.com/gr-0x076/incidentlens)** | Python · FastAPI · Hindsight · Groq | Explores using agent memory to recall past post-mortems for incident triage. |
| **[Pulse Incident Engine](https://github.com/gr-0x076/pulse-incident-engine)** | Node.js · Express · React · Socket.IO | A real-time incident dashboard with state transitions and alert deduplication. |
| **[ContextMesh](https://github.com/gr-0x076/multimodal_rag)** | Python · ChromaDB · Groq | A multimodal RAG project for retrieving evidence across video, audio, PDFs, and images. |
| **[Cassava Leaf Disease](https://github.com/gr-0x076/cassava-leaf-disease)** | Python · PyTorch · ConvNeXt-Tiny | End-to-end vision pipeline (21.4K images); **0.8875 Kaggle Private LB** (0.8855 Public; 89.5% local w/ 4× TTA) via progressive resizing, label smoothing & `bf16` AMP. |

---

### About Me

```bash
❯ whoami
Mohith GR · CS undergrad @ SST & BS Data Science @ IIT Madras

❯ what I'm doing
Learning C/Python internals, exploring open source, and learning by building

❯ notes & logs
https://github.com/gr-0x076/work-journal
```
