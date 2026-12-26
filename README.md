# Long-time limits of Dunkl and Bessel processes on and off the walls

**Zhouding Liu** · Research preprint · 6 pages

[Read the paper](Dunkl_Limits.pdf) · [LaTeX source](Dunkl_Limits.tex) · [Voit's questions and conjectures](https://arxiv.org/abs/2609.10040)

## Which reflections remain visible at large times?

Michael Voit proved central limit theorems for regular drift and discussed a strong law, singular drift, and starting points proportional to the observation time. See the discussion after Theorem 1.5 and Corollary 1.8, and before Example 2.5 in his preprint.

**Theorem 1.1** uses [Gallardo and Yor's time inversion](https://doi.org/10.1007/s00440-004-0399-y) to obtain the strong law for every drift and starting point. The quantitative result concerns the whole future path. Write $Z$ for the driftless process from zero with only the roots perpendicular to the drift $\lambda$. Then

$$
\left\|\mathcal L\big((X_t-t\lambda)_{t\ge T}\big)-
\mathcal L\big((Z_t)_{t\ge T}\big)\right\|_{\mathrm{TV}}=O(T^{-1/2}).
$$

The paper computes the first correction and the leading probability of a late departure from a neighborhood of the limiting velocity.

- Theorem 1.2 gives the limit from a moving start $Tu$ for two vectors in a common closed chamber, including singular directions.
- Theorem 4.1 gives all limiting centers and weights for the Dunkl process across different chambers. The weights come from shortest paths on finite reflection orbits.
- Section 5 distinguishes the chi-square law of the squared norm from the proposed interpretation in terms of coordinate squares. A two-dimensional example gives a coordinate whose square has no gamma law.

This is an AI-assisted, unrefereed proof. Independent checks of the local change of measure and the orbit coefficients are welcome.

Build with `latexmk -pdf Dunkl_Limits.tex` using TeX Live.

**Keywords** — Dunkl process, Bessel process, Weyl chamber, time inversion, singular drift, reflection groups, strong law, total variation, central limit theorem.
