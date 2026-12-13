# PhiEng technical report

Source for the 22-page technical report on PhiEng 0.5.0.

- `main.tex` — LaTeX source
- `report-style.sty` — shared report style
- `main.pdf` — the compiled report
- `LICENSE-paper.md` — CC BY 4.0 notice

## Build

```bash
tectonic -X compile main.tex
```

The report is not a peer-reviewed publication. The numbers come from the
repository's tests, stress documents, and benchmark matrices. The author
designed the architecture, crate boundaries, determinism constraints, and test
criteria. AI coding tools were used to implement the code; the author wrote and
verified the stress and parity tests and the measurements.

## Links

- Report PDF: https://muhammadomaransari.github.io/assets/papers/phieng-technical-report.pdf
- Source: https://github.com/MuhammadOmarAnsari/phi_eng
- Portfolio: https://muhammadomaransari.github.io/papers.html
