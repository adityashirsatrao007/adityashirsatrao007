# Aditya Shirsatrao

**I build and evaluate machine learning systems: Indic speech, retrieval (RAG), voice agents and computer vision.**

Final-year B.Tech in AI & Data Science (CGPA 8.3), Solapur, India. Looking for a 6-month **AI/ML internship, January to June 2027**. Open to relocation across India.

[Portfolio](https://adityashirsatrao007.github.io/) · [Resume](https://adityashirsatrao007.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/adityashirsatrao/) · [Email](mailto:adityashirsatrao007@gmail.com)

## Selected work

| Project | What it shows | Result |
| --- | --- | --- |
| [**IRIS: image provenance**](https://github.com/adityashirsatrao007/iris-2027) | Do restored photos get mistaken for AI-generated ones? ResNet-50 probe and an audit of two released detectors on 3,000 images. | 86.7% ± 1.5% accuracy over 3 seeds. The large false-positive rates in the source abstract [did not reproduce](https://github.com/adityashirsatrao007/iris-2027/blob/main/docs/RESULTS.md). |
| [**Indic RAG evals**](https://github.com/adityashirsatrao007/indic-rag-evals) | Hindi and Marathi retrieval, scored on 240 questions from AI4Bharat's IndicQA. | Character n-grams beat BM25: Recall@1 of 0.908 against 0.829. |
| [**Indian-language ASR benchmark**](https://github.com/adityashirsatrao007/sarvam-asr-benchmark) | WER and CER by language and domain, comparing Sarvam `saaras:v3` with Whisper small. | Hindi WER of 0.109 for Sarvam against 0.615 for Whisper; English is level at 0.079. A small sample: 16 clips. |
| [**Voice-agent regression gate**](https://github.com/adityashirsatrao007/voice-agent-regression) | CI fails when a prompt change makes the agent worse. | 16 scenarios and 6 gated metrics. The default backend is a mock; LangGraph and OpenAI-compatible backends are included. |
| [**Solar panel dust detection**](https://github.com/adityashirsatrao007/solar-panel-dust-detection-xai) | EfficientNet-B2 features with an SVM, explained with Grad-CAM, SHAP and LIME. | 86.4% accuracy in 5-fold cross-validation on 3,406 images. The data contains duplicate photos, so [treat it as provisional](https://github.com/adityashirsatrao007/solar-panel-dust-detection-xai#known-data-issues). |
| [**RAG knowledge assistant**](https://github.com/adityashirsatrao007/rag-knowledge-assistant) | FastAPI service with BM25 and dense retrieval, source citations and Docker. | On 1,000 SQuAD questions, hybrid search puts the right passage in the top five 94.8% of the time, against 91.1% for BM25. |

## Open source

- [stanfordnlp/dspy #10569](https://github.com/stanfordnlp/dspy/pull/10569): clear error when a student predictor has no language model set
- [sarvamai/sarvam-ai-cookbook #187](https://github.com/sarvamai/sarvam-ai-cookbook/pull/187): CI now reports validation failures on fork pull requests
- [hiero-ledger/hiero-sdk-python #1006](https://github.com/hiero-ledger/hiero-sdk-python/pull/1006): unit tests for `crypto_utils`

## Publications (co-author)

- [StyleSense: A Lightweight MobileNet-Based Framework for Real Time Personalized Fashion Recommendation](https://doi.org/10.1109/ICNGWCET70105.2026.11800325), IEEE ICNGWCET 2026
- [Deep Multilingual Sentiment Analysis using Uncased BERT Representations](https://doi.org/10.1109/ICCTWC68241.2026.11583557), IEEE ICCTWC 2026

## Hackathons

- 1st place, Hack to Future 3.0 (600+ teams), with the [SentinelX](https://github.com/SurajsinghBayas/SentinelX) team
- 1st runner-up, Orchathon 2K26 (800+ teams)

## Tools

Python, PyTorch, TensorFlow, scikit-learn, Hugging Face, FastAPI, Docker, GitHub Actions, PostgreSQL, SQL, C++
