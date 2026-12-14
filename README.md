# The first construction-dependent moments of random subframes of equiangular tight frames

**Kenan Jiang and Chengjian Xu** · Preprint

[Read the paper](main.pdf) · [LaTeX source](main.tex) · [In the collection](https://github.com/LabmemJiang/math/tree/main/finite-etf-moments)

For equiangular tight frames of the same size, the first expected spectral moment after independent erasures that can depend on the construction has order six over the complex numbers and order ten over the reals. The paper gives explicit pairs of frames and exact differences under independent and uniform fixed-size sampling.

## Reproduce the calculations

Use Python 3.9 or later with the standard library. The script checks the triangle phases, Eulerian words and signed five-vertex counts for the finite examples. Run from the repository root.

```sh
python -B verify_etf_moments.py
```

## Build the paper

The source uses the AMS article class and includes the bibliography. With TeX Live, run the command twice from the repository root. Replace `OUTPUT_DIRECTORY` with an existing directory outside the repository.

```sh
pdflatex -interaction=nonstopmode -halt-on-error -output-directory=OUTPUT_DIRECTORY main.tex
```
