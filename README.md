# Deep Learning — AIRINA Labs

A Quarto-based course site for **Deep Learning**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/deep-learning/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/apprentissage-profond/>
- **Sister sites**: [ML](https://airina-labs.github.io/machine-learning/) · [MLOps](https://airina-labs.github.io/mlops/) · [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Numerical Analysis with Python](https://airina-labs.github.io/numerical-analysis-python/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/     # ML→DL · MLP+backprop · CNN · Transformers · Training-in-practice
├── labs/         # First network on MNIST (MLP + CNN, 150 lines)
├── resources.qmd # Textbooks, paper reading list, PyTorch ecosystem
├── assets/styles.css      # DL-crimson + rose brand
├── _quarto.yml            # execute.eval=false (GPU-in-CI is a rabbit hole)
└── .github/workflows/publish.yml
```

## Local development

```bash
pip install quarto-cli torch torchvision matplotlib tqdm
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026dl,
  title        = {Deep Learning},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/deep-learning/}}
}
```
