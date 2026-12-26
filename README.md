# Handwritten Answer Evaluation Using TrOCR & Deep Semantic Text Analysis

An end-to-end automated grading pipeline for **handwritten descriptive answer scripts** combining image preprocessing, transformer-based OCR (**TrOCR**), NLP cleaning, and **Sentence-BERT (SBERT)** semantic similarity with a weighted rubric scoring mechanism — backed by a PRISMA systematic literature review (38 papers) and an **IEEE-format research paper**.

- **Course:** Machine Learning & Deep Learning (Team C-03)
- **Faculty Guide:** Prof. Kaushik Mallibhat
- **Institution:** School of ECE, KLE Technological University, Hubballi
- **Documents:** [IEEE Final Paper](./docs/Handwritten_Answer_Evaluation_IEEE_Paper.pdf) · [Extended Draft (with figures)](./docs/Handwritten_Answer_Evaluation_Extended_Draft.pdf) · [Presentation](./docs/Handwritten_Answer_Evaluation_Presentation.pptx)

---

## Proposed Pipeline
![Proposed Evaluation Pipeline](./images/fig_01.png)

1. **Custom Dataset Creation:** 5-question descriptive test collected from **35 students (175 handwritten answers)** with natural handwriting variations and manual ground-truth grades (`0–5` scale).
2. **Image Preprocessing:** Grayscale conversion, median/Gaussian denoising, adaptive thresholding, skew correction, and margin cropping.
3. **Handwritten OCR (TrOCR):** Transformer-based line-level text extraction with spacing normalization and Levenshtein-distance correction.
4. **Semantic Analysis (SBERT):** NLP normalization, lemmatization, stopword removal, and dense sentence embeddings via **`all-MiniLM-L6-v2`**.
5. **Weighted Rubric Scoring:**
   $$\text{Final Score} = 0.6 \times \text{Semantic} + 0.3 \times \text{Grammar} + 0.1 \times \text{Coherence}$$
   Scaled to `0–5` marks: $\text{Marks} = \frac{\text{Final Score}}{100} \times 5$ (with keyword coverage feedback).

---

## Systematic Literature Review (PRISMA)
| PRISMA Flow Diagram (38 Included Studies) | Literature Synthesis Diagram |
| --- | --- |
| ![PRISMA Flow Diagram](./images/fig_05.jpg) | ![Literature Synthesis Diagram](./images/fig_03.png) |

---

## Experimental Results

### OCR Block Performance (TrOCR)
| Metric | Value |
| --- | --- |
| **Character Recognition Accuracy** | **93.39%** |
| **Character Error Rate (CER)** | **6.61%** |
| **Word Error Rate (WER)** | **10.07%** |
| **Precision / Recall / F1** | **90.62% / 93.88% / 92.22%** |

### Semantic Grading Benchmark: SBERT vs. LLM
| Model | Exact Match (%) | ±1 Tolerance (%) | MAE | RMSE | Pearson $r$ | Cohen's $\kappa$ | QWK |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **SBERT (`all-MiniLM-L6-v2`)** | **79.05%** | **95.24%** | **0.2571** | **0.5936** | **0.7526** | **0.6854** | **0.7335** |
| LLM (`LLaMA-3-8B-Instruct`) | 56.19% | 93.33% | 0.5048 | 0.7988 | 0.5172 | 0.3435 | 0.5099 |

| Human vs. Model Marks (Sample) | Score Deviation Across Answers |
| --- | --- |
| ![Human vs Model Marks Comparison](./images/fig_08.jpg) | ![Human-Model Score Deviation](./images/fig_09.jpg) |

## Future Work
- Expand dataset size, question complexity, and subject domains
- Incorporate multiple human raters to establish stronger ground truth and lower bias
- Add explainable feedback justifying assigned marks for each student response

## Repository Structure
```text
├── docs/
│   ├── Handwritten_Answer_Evaluation_IEEE_Paper.pdf
│   ├── Handwritten_Answer_Evaluation_Extended_Draft.pdf
│   └── Handwritten_Answer_Evaluation_Presentation.pptx
├── images/
│   └── ... (pipeline, PRISMA diagram, taxonomy & score evaluation plots)
└── README.md
```

## Authors (Team C-03)
- Gouri V Kunchanur (`01FE23BEC128`)
- R Prerana (`01FE23BEC157`)
- Pavankumar Bill (`01FE23BEC156`)
- Guide: Prof. Kaushik Mallibhat
