# CSE 200 — Assignment 1: Paper Reproduction in LaTeX

LaTeX reproduction of the academic paper ***"The Language of Motion: Unifying Verbal and Non-verbal Language of 3D Human Motion"*** (Chen et al., Stanford University; project page: [languageofmotion.github.io](https://languageofmotion.github.io)) completed for **CSE 200: Technical Writing and Presentation** at Bangladesh University of Engineering and Technology (BUET).

> **Attribution:** All research content, authors, and original concepts belong to Changan Chen, Juze Zhang, Shrinidhi K. Lakshmikanth, Yusu Fang, Ruizhi Shao, Gordon Wetzstein, Li Fei-Fei, and Ehsan Adeli (Stanford University). This repository is a typesetting/reproduction exercise in LaTeX using the ACM `acmart` template.

## Document Details

- **Document class:** `acmart` (`[manuscript,review]`) with `ACM-Reference-Format.bst`
- **Packages used:** `graphicx`, `booktabs`, `amsmath`, `algorithm`, `algpseudocode`
- **References:** 11 BibTeX entries in `2305089/references.bib`
- **Figures:** 7 figures (`2305089/figures/figure1.png`–`figure7.png`)
- **Sections:**
  1. Introduction (`sections/introduction.tex`)
  2. Related Work (`sections/relatedwork.tex`)
  3. Method (`sections/method.tex`) — preliminaries, tokenization, modality alignment pre-training, instruction-following post-training, and language model training details
  4. Experimental Results (`sections/results.tex`) — setup, quantitative evaluation, ablation & data efficiency, qualitative comparison, and editable gesture generation
  5. Discussion (`sections/discussion.tex`) — advantages, limitations, and future work

## Repository Structure

```text
.
├── 2305089.pdf                       # Compiled PDF output
├── 2305089/
│   ├── main.tex                      # Main LaTeX entry point
│   ├── acmart.cls                    # ACM document class
│   ├── ACM-Reference-Format.bst      # ACM bibliography style
│   ├── references.bib                # BibTeX references
│   ├── sections/                     # Modular paper sections (5 .tex files)
│   └── figures/                      # figure1.png – figure7.png
└── README.md
```

## How to Compile

From inside `2305089/` with a LaTeX distribution (TeX Live / MiKTeX) installed:

```bash
cd 2305089
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

You can also view the pre-compiled document directly in `2305089.pdf`.

## Course Info

- **Course:** CSE 200 — Technical Writing and Presentation (BUET)
- **Assignment:** Assignment 1 — Reproducing an Academic Paper in LaTeX (July 13, 2026)
- **Student:** Dipbroto Karmokar Dip (`2305089`)
