# Pravin Raj E

**I study why medical AI fails at hospitals it hasn't seen, and build tools that catch it before it does.**

Research Intern at **Sungkyunkwan University (SKKU)**, South Korea · B.Tech AI & Data Science '28, Chennai Institute of Technology · open to research roles for 2027

[LinkedIn](https://www.linkedin.com/in/pravinraj-e) · [Email](mailto:epravinraj0761@gmail.com)

---

### Now

At SKKU I'm measuring, one cause at a time, why prostate MRI cancer-detection models lose performance at unseen hospitals (image quality, field of view, misalignment between sequences), and building a detection framework around those measurements.

### Research code

Every repo has a test pipeline and an honest limitations section.

| Project | What it found |
|---|---|
| [**RETFound vs ImageNet for diabetic retinopathy**](https://github.com/Pravinraje0761/DIABETICS-AND-FUNDUS-IMAGES) | Retinal foundation-model pretraining did not reduce the loss of grading agreement on two external datasets. Preprint. |
| [**When more preprocessing hurts**](https://github.com/Pravinraje0761/POLYP-DETECTION) | One gray-world white-balance step pushed a segmentation-guided polyp classifier to 0.41 F1; colour augmentation recovered most of it (0.89). |
| [**Benchmark reliability audit**](https://github.com/Pravinraje0761/benchmark_reliability_audit_protien_peptides) | Across 5,490 model fits, the negative-set rule explained 71% of the variance in MCC; the model pipeline explained 15%. |
| [**NeoGuard**](https://github.com/Pravinraje0761/neogaurd) | Research prototype for newborn jaundice screening from phone photos, with a quality gate that asks for a retake instead of guessing. |
| [**Dental X-ray leakage audit**](https://github.com/Pravinraje0761/AI-orthodontics) | Found that every test image had a copy in the training set, and withdrew the original accuracy figure. |

### Tools

- [**shiftcard**](https://github.com/Pravinraje0761/shiftcard): a one-command report card for how an image classifier holds up under realistic shifts (exposure, white balance, compression, resolution), including whether abstaining on low confidence still protects you.

### Engineering

- [**RootCause AI**](https://github.com/Pravinraje0761/ROOTCAUSE_AGENT): an agent that investigates production failures with competing hypotheses, Bayesian belief updates and sandboxed experiments. LangGraph, FastAPI, React, Docker.
- [**BHARATGURU**](https://github.com/Pravinraje0761/BHARATAI): adaptive multilingual AI tutor (12 Indian languages) with misconception detection and citation-checked retrieval.
- [**RevoraAI**](https://github.com/Pravinraje0761/Revora-AI), [**AI Interview Readiness**](https://github.com/Pravinraje0761/AI_FORGEHACKATHON), [**AI Digital Bodyguard**](https://github.com/Pravinraje0761/AI_SECURITY_ASSISTANT): full-stack builds with FastAPI, Next.js and React.

### Tools I use

Python · PyTorch · scikit-learn · OpenCV · FastAPI · LangGraph · React / Next.js · TypeScript · Docker · PostgreSQL
