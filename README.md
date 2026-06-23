---
title: Morgan-Tanglish-v7
tags:
- sentence-transformers
- sentence-similarity
- feature-extraction
- tanglish
- code-mixed
- tamil
- indian-nlp
- embeddings
library_name: sentence-transformers
license: apache-2.0
base_model: sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
pipeline_tag: sentence-similarity
---

# Morgan-Tanglish-v7

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20792177.svg)](https://doi.org/10.5281/zenodo.20792177)

**The first sentence embedding model specifically designed for Romanised Indian code-mixed text.**

This is **Tanglish** — Tamil and English mixed in Roman script. It's how 80+ million Tamil speakers communicate on WhatsApp, YouTube, Instagram, and Reddit every day. Existing sentence transformers fail on this text because they were trained on formal multilingual corpora with no exposure to code-switching patterns. We built the model that understands how Indians actually type.

---

## 🚀 TanglishSTS Benchmark Performance

We evaluated **Morgan-Tanglish-v7** against leading models on **TanglishSTS**, our human-annotated semantic similarity benchmark tailored for Romanised Tamil-English.

### Main Results (Spearman Correlation ↑)

| Model | TanglishSTS | Parameters |
|---|---|---|
| **Morgan-Tanglish-v7 (ours)** | **0.8689** | 118M |
| L3Cube-IndicSBERT | 0.7642 | 118M |
| BAAI/bge-m3 | 0.7583 | 570M |
| all-MiniLM-L6-v2 | 0.7510 | 22.7M |
| paraphrase-multilingual-MiniLM-L12-v2 | 0.7279 | 118M |

**Key Highlights:**
- **+15.79 points** over `all-MiniLM-L6-v2` on TanglishSTS
- **+11.06 points** over `BAAI/bge-m3` (570M params) with only 118M params
- **+10.47 points** over `L3Cube-IndicSBERT` (existing Indian model)
- Outperforms across multiple domains: Movies, College, Work/Salary, Gym/Fitness, Tech, and Startups.

---

## 💻 Usage

Using this model is easy with `sentence-transformers`:

```bash
pip install -U sentence-transformers
```

```python
from sentence_transformers import SentenceTransformer
from sentence_transformers.util import cos_sim

model = SentenceTransformer("vishnu3105/Morgan-Tanglish-v7")

sentences = [
    "bro office ku late ah vanthen romba tired ah iruku",
    "machan office reach aaga late aachu semma tiredness ah iruku",
    "nalla movie da climax twist semma mass irundhuchu",
]

embeddings = model.encode(sentences)

# embeddings[0] and embeddings[1] → HIGH similarity (same meaning)
# embeddings[0] and embeddings[2] → LOW similarity (different topic)
print(cos_sim(embeddings[0], embeddings[1]))  # ~0.78
print(cos_sim(embeddings[0], embeddings[2]))  # ~0.03
```

### Ideal Use Cases
- Semantic search over Tanglish/Indian English text corpora
- RAG systems for Indian language chatbots
- Duplicate detection in Indian social media content
- Customer support ticket matching for Indian companies

---

## 🧠 Training Details

### 1. The Corpus
Built on **Tanglish-Corpus-185k**, the largest Romanised Tanglish corpus from scratch. Filtered 1.8 million raw YouTube/Reddit comments using custom morphological filtering and a data-mined Tamil lexicon to curate 185,973 extremely clean Tanglish sentences.

### 2. The Pairs
We constructed **86,438 training pairs** using a mix of:
- **Concept Cluster Training (Novel)**: Generated 6 maximally different expressions of identical concepts, explicitly addressing the lexical gap problem.
- Hard negatives mined from the corpus.
- Targeted domain-specific pairs spanning multiple real-world scenarios.
- LLM-generated paraphrases using Llama 3.3 70B.

### 3. Loss Functions
Fine-tuned on `paraphrase-multilingual-MiniLM-L12-v2` using a multi-task learning approach combining:
- **Multiple Negatives Ranking Loss (MNRL)** for hard negatives and paraphrases.
- **CoSENTLoss** for human-scored similarity pairs.

---

## ⚠️ Limitations

- **Hinglish Coverage**: Trained primarily on Tanglish. Hinglish performance is untested.
- **Formal Tamil**: Not intended for native-script formal Tamil. Use IndicSBERT for that.
- **Social Media Drift**: Internet slang evolves; the model may underperform on very recent slang not in the 2026 dataset.

---

## 🔗 Related Resources

- **Live Demo:** [Morgan-Tanglish-Demo](https://huggingface.co/spaces/vishnuexe/Morgan-Tanglish-Demo)
- **TanglishSTS Benchmark:** [vishnuexe/TanglishSTS](https://huggingface.co/datasets/vishnuexe/TanglishSTS)
- **Training Corpus:** [vishnuexe/Tanglish-Corpus-185k](https://huggingface.co/datasets/vishnuexe/Tanglish-Corpus-185k)

---

## 📄 Citation

```bibtex
@misc{vishnu2026morgantanglish,
  title={Morgan-Tanglish-v7: Sentence Embeddings for Romanised Tamil-English Code-Mixed Text},
  author={Vishnu N},
  year={2026},
  publisher={Zenodo},
  doi={10.5281/zenodo.20792177},
  url={https://doi.org/10.5281/zenodo.20792177},
  note={Model: huggingface.co/vishnuexe/Morgan-Tanglish-v7}
}
```

**About:** Built by Vishnu N, Sri Sairam Institute of Technology. Filling the gap that neither academic NLP research nor the industry has addressed: a production-grade sentence embedding model for how real Tamil speakers actually communicate online.