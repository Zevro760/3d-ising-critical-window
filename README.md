# Magnetization in the critical window of the three-dimensional Ising model on a torus

**Anonymous preprint · v1** &nbsp; · &nbsp; [Read the paper (PDF, 39 pages)](Magnetization_3D_Ising.pdf) · [LaTeX](main.tex) · [BibTeX](citation.bib) · [Release v1](https://github.com/Zevro760/3d-ising-critical-window/releases/tag/v1)

Does a change of temperature near criticality simply rescale the magnetization? For the zero-field, nearest-neighbor **3D Ising model** on a periodic cube, Theorem 1 gives a conditional negative answer. Even after division by the standard deviation at each temperature, the limiting distribution determines the position in the critical window.

> **Assumptions.** Theorem 1 depends on critical lattice estimates from preprints by Huang and Goel. Sections 2 and 3 specify the inputs. The precise versions used here are listed below.

## The result

On the high-temperature side, decrease the inverse temperature from its critical value until the susceptibility on the same torus falls by half. Call this change $w_L$. Write the inverse temperature as $\beta_c+s_L w_L$.

For every sequence $s_L\to s$ with $s$ finite, along all integer side lengths tending to infinity, the paper obtains the following conclusions under the stated assumptions.

- In units of the **critical** standard deviation, the total magnetization converges in law and in all moments. The limiting variance $v(s)$ is real analytic, has positive derivative and takes every positive value.
- In units of the standard deviation **at the temperature in question**, distinct values of $s$ still give distinct limiting laws.
- The limiting fourth moment divided by the square of the limiting second moment lies strictly between 1 and 3. The theorem makes no claim that this ratio is monotone in $s$.

## Where to check the argument

| Question | Pages |
| --- | --- |
| What is the exact statement? How does the torus problem differ from bulk limits? | 1–8 |
| How are the periodic critical field and the spin and bond predictions obtained? | 9–21 |
| Why do the purely thermal terms cancel? | 21–29 |
| Why is the derivative of the limiting variance positive? | 30–36 |
| Which papers are cited? | 36–39 |

### External inputs

- [T. C. Huang · Hexagon 2612.02399v2](https://hexagonmath.org/2612.02399v2) — critical spin-field and conditional estimates, reference [39].
- [D. Goel · Hexagon 2612.03280v1](https://hexagonmath.org/2612.03280v1) — thermal estimates, reference [29].
- [D. Goel · v1, Lemma 3.1](https://github.com/david44hello/paper_3d-ising-massive-continuum-limit/blob/v1/paper/3d_ising_massive_continuum_limit_v1.tex#L608-L773) — bond comparison, reference [33], Zenodo 25438018.

## Citation and verification

Cite the [versioned release](https://github.com/Zevro760/3d-ising-critical-window/releases/tag/v1) using the [BibTeX entry](citation.bib). The repository account identifies the host of the files. The manuscript is unsigned.

The [checksums](SHA256SUMS.txt) cover the PDF, LaTeX source and BibTeX entry. The bibliography is included in `main.tex`. To reproduce the PDF in a POSIX shell, run the following commands in the source directory.

```sh
export SOURCE_DATE_EPOCH=1797854400
export FORCE_SOURCE_DATE=1
for pass in 1 2 3
do
  pdflatex -no-shell-escape -file-line-error -halt-on-error -interaction=nonstopmode main.tex || exit 1
done
```

With pdfTeX 1.40.26 (TeX Live 2024) and the original package versions, the resulting `main.pdf` matched `Magnetization_3D_Ising.pdf` byte for byte. Other TeX installations may produce different file hashes.

## Version verification

```text
Manuscript SHA-256: 65898c3b6bb8c6fa1faf58a3bef5b29311c0823b8b335dc71ac7d3526678d21a
Private record SHA-256: 0b6dfa13d257a360e96fe6100dd501d4b1bb60595aea02255f81545edda06ec7
```

## Use of AI

Generative AI was used in the mathematical work and in writing this paper.
