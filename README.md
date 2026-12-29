# Aditya Shirsatrao

**I build and evaluate machine learning systems: LLM agents, retrieval (RAG), Indic speech and computer vision.**

Final-year B.Tech in AI & Data Science (CGPA 8.3), Solapur, India. Looking for a 6-month **AI/ML internship, January to June 2027**. Open to relocation across India.

[Portfolio](https://adityashirsatrao007.github.io/) · [Resume](https://adityashirsatrao007.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/adityashirsatrao/) · [Email](mailto:adityashirsatrao007@gmail.com)

## Selected work

| Project | What it shows | Result |
| --- | --- | --- |
| [**RAG knowledge assistant**](https://github.com/adityashirsatrao007/rag-knowledge-assistant) ([live demo](https://adityashirsatrao007.github.io/rag-demo/)) | FastAPI service with BM25 and dense retrieval, source citations and Docker. | On 1,000 SQuAD questions, hybrid search puts the right passage in the top five 94.8% of the time, against 91.1% for BM25. |
| [**ChargeOps Agent**](https://github.com/adityashirsatrao007/chargeops-agent) | An agent that diagnoses EV charger faults through 6 MCP tools and needs human approval before it creates a work order. LangGraph, FastAPI, SQL and Docker, on synthetic data. | 22 of 24 test questions passed in one run with a 4B open model on CPU, including all 5 safety cases. |
| [**Marathi Deepfake Shield**](https://github.com/adityashirsatrao007/marathi-deepfake-shield) | Final-year project: detects AI-generated Marathi speech in files or a live stream. Logistic regression on frozen Wav2Vec2 XLS-R embeddings, served with FastAPI and WebSocket. | 14 of 300 held-out real clips (4.7%) were wrongly flagged. Fakes so far come from one text-to-speech family, MMS-TTS. |
| [**IRIS: image provenance**](https://github.com/adityashirsatrao007/iris-2027) | Do restored photos get mistaken for AI-generated ones? ResNet-50 probe and an audit of two released detectors on 3,000 images. | 86.7% ± 1.5% accuracy over 3 seeds. The large false-positive rates in the source abstract [did not reproduce](https://github.com/adityashirsatrao007/iris-2027/blob/main/docs/RESULTS.md). |
| [**Indic RAG evals**](https://github.com/adityashirsatrao007/indic-rag-evals) | Hindi and Marathi retrieval, scored on 240 questions from AI4Bharat's IndicQA. | Character n-grams beat BM25: Recall@1 of 0.908 against 0.829. |
| [**Indian-language ASR benchmark**](https://github.com/adityashirsatrao007/sarvam-asr-benchmark) | WER and CER by language and domain, comparing Sarvam `saaras:v3` with Whisper small. | Hindi WER of 0.109 for Sarvam against 0.615 for Whisper; English is level at 0.079. A small sample: 16 clips. |
| [**Voice-agent regression gate**](https://github.com/adityashirsatrao007/voice-agent-regression) | CI fails when a prompt change makes the agent worse. | A real 3B model passed only 6 of 16 scenarios; reading the failures showed made-up phone numbers and an obeyed prompt injection. |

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

Python, PyTorch, TensorFlow, scikit-learn, Hugging Face, LangGraph, MCP, FastAPI, Docker, GitHub Actions, PostgreSQL, SQL, C++
