# Reproducible No-Code Statistical Analysis Core

This repository contains the statistical core described in:

"A No-Code Web-Based Architecture for Reproducible Statistical Analysis Using Python"

The package implements validated statistical workflows for descriptive,
inferential, and relational statistical analysis using the Python scientific ecosystem.

## Scope
This repository exposes the analytical core only. The web-based interface
(Streamlit) operates as a separate execution layer and is not included here.
Validation procedures are described in the accompanying paper.

## Reproducibility
All analytical procedures are deterministic. When stochastic components are involved,
fixed random seeds are enforced to guarantee reproducibility.

## Requirements
- Python >= 3.9

## License
Released for academic and research use.
