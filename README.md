# Awesome Tensor Geometry

A curated collection of papers, books, lectures, and tools on tensor geometry, with a focus on OpenAI’s Euclidean and arithmetic tensor geometry and their applications to matrix multiplication, the Riemann Hypothesis, and related mathematical problems.

Inspired by [Awesome Machine Learning](https://github.com/josephmisiti/awesome-machine-learning) and the [Awesome](https://github.com/sindresorhus/awesome) community. This is an independent resource list, unaffiliated with OpenAI.

**Last curated: December 20, 2026.** OpenAI describes its [mathematical releases](https://github.com/openai/math) as research materials at different stages of verification. Entries below distinguish source manuscripts, background literature, exposition, and proof artifacts. Inclusion is not an independent verification of a theorem; consult the [release history](https://github.com/openai/math/blob/main/history.md) for revisions and withdrawals.

## Contents

- [Start here](#start-here)
- [Foundations](#foundations)
- [Euclidean tensor geometry](#euclidean-tensor-geometry)
- [Arithmetic tensor geometry](#arithmetic-tensor-geometry)
- [Matrix multiplication](#matrix-multiplication)
- [The Riemann Hypothesis](#the-riemann-hypothesis)
- [Further applications](#further-applications)
- [Expositions and lectures](#expositions-and-lectures)
- [Proof artifacts and research indexes](#proof-artifacts-and-research-indexes)
- [Contributing](#contributing)
- [License](#license)

## Start here

Here, *tensor geometry* primarily concerns algebraic tensors, transformations of tensors, and geometric invariants that measure their asymptotic behavior. Background in multilinear algebra is useful throughout; the arithmetic branch also calls for algebraic number theory, valuations, and heights.

The following is a suggested reading order, not a complete theorem dependency graph:

1. **Learn the language:** tensor rank, restriction, tensor products, and asymptotic spectra in [Foundations](#foundations).
2. **See the geometric picture:** read Baitian Li’s [introductory diary](https://www.cs.columbia.edu/~baitian/writing/asymptotic-spectrum/2026-12-13-diary-00.html), then the [Euclidean manuscript](#euclidean-tensor-geometry).
3. **Choose a branch:** follow the [matrix multiplication](#matrix-multiplication) papers for complexity, or [arithmetic tensor geometry](#arithmetic-tensor-geometry) and adelic comparison for number theory.
4. **Read an application:** the [extended Riemann hypothesis manuscript](#the-riemann-hypothesis) is the main number-theoretic destination of this list.
5. **Check scope and versions:** use the upstream [manuscript map](https://github.com/openai/math/blob/main/CONTENTS.md) and manuscript-specific formalization notes before drawing conclusions about what has been verified.

**Entry labels:** `Background` identifies foundational literature; `Preprint` identifies a research manuscript; `Exposition` identifies explanatory material; `Artifact` identifies source code or verification documentation; `Index` identifies a navigation resource. These describe resource types, not confidence scores.

## Foundations

- [Tensors: Geometry and Applications](https://cir.nii.ac.jp/crid/1970586434817937539?lang=en) — J. M. Landsberg, 2012. `Background`. Book-length treatment of tensor geometry and its applications; AMS Graduate Studies in Mathematics, volume 128. Link is a bibliographic record.
- [The asymptotic spectrum of tensors](https://doi.org/10.1515/crll.1988.384.102) — Volker Strassen, 1988. `Background`. Foundational reference for the spectral approach to asymptotic tensor problems.
- [Universal points in the asymptotic spectrum of tensors](https://arxiv.org/abs/1709.07851) — Matthias Christandl, Péter Vrana, and Jeroen Zuiddam, 2017; revised 2018. `Background`. Develops quantum functionals and connects tensor spectra with quantum information.
- [Jeroen Zuiddam’s dissertation](https://staff.fnwi.uva.nl/j.zuiddam/diss/diss_v2.pdf) — `Background`, PDF. Extended treatment of asymptotic spectra, including tensors and Strassen’s support functionals.
- [Linear and Sublinear Diversities](https://arxiv.org/abs/2412.07092) — David Bryant and Paul Tupper, 2024. `Preprint`. Related geometric background on quantities assigned to finite sets of points and their embeddings.
- [The asymptotic spectrum of tensors is connected](https://arxiv.org/abs/2611.34664) — Péter Vrana and Jeroen Zuiddam, 2026. `Preprint`. Recent work on the topology of the complex tensor spectrum and interpolation of spectral points.

## Euclidean tensor geometry

OpenAI’s November manuscript assigns geometric costs to tensors with factors placed at sites in a real Hilbert space. Its description connects the cost of a shared bit to normalized mean width; for three sites, this becomes half the triangle’s perimeter. See the [manuscript’s overview and scope notes](https://github.com/openai/math/tree/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026).

- [Euclidean geometry in the asymptotic spectrum of tensors](https://github.com/openai/math/tree/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026) — OpenAI, November 24, 2026 edition. `Preprint`. Central theory paper; includes PDF, LaTeX source, citation information, and links to selected formalized results.
- [Euclidean Tensor Geometries, Attribution Issues, and AI Regurgitation of Diversity Theory](https://nzmathsoc.org.nz/wp-content/uploads/2026/12/abstract_book-1.pdf#page=11) — David Bryant, December 2026. `Exposition`, conference abstract, PDF. Discusses connections with earlier diversity theory and raises attribution questions; useful context for the theory’s intellectual history.

## Arithmetic tensor geometry

The arithmetic branch studies tensor approximation subject to both Euclidean and divisibility conditions. The [foundational manuscript](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026) and its adelic companion connect these geometric costs with number fields and their completions.

- [Arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Arithmetic-tensor-geometry-December-11-2026) — OpenAI, December 11, 2026 edition. `Preprint`. Introduces bounds for shared-index tensors under simultaneous approximation conditions; the starting point for the arithmetic branch.
- [Adelic comparison for tensors and Hodge filtrations](https://github.com/openai/math/tree/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026) — OpenAI, December 11, 2026 edition. `Preprint`. Companion comparison framework over number fields.
- [Simultaneous adelic comparison and arithmetic tensor geometry](https://github.com/openai/math/tree/main/preprints/Simultaneous-adelic-comparison-and-arithmetic-tensor-geometry-December-14-2026) — OpenAI, December 14, 2026 edition. `Preprint`. Later development accompanying the papers on sums of perfect powers.

The December 11 editions were announced in the [December 12 release](https://github.com/openai/math/blob/main/history.md#december-12-2026); manuscript dates and release dates are distinct.

## Matrix multiplication

The exponent $\omega$ describes the asymptotic number of scalar arithmetic operations needed to multiply square matrices. The October and November manuscripts address different parts of the claimed $\omega = 9/4$ result: an upper bound and a matching lower bound. Preserve their field assumptions when citing them.

- [An Upper Bound of 9/4 for the Matrix Multiplication Exponent](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026) — OpenAI, October 2, 2026. `Preprint`. States $\omega \leq 9/4$ over the complex numbers; precedes the November Euclidean geometry release.
- [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026) — OpenAI, November 24, 2026. `Preprint`. States $\omega_F = 9/4$ over every field, with a lower-bound argument using tensor networks and the Euclidean framework.
- [Matrix multiplication formalization scope](https://github.com/openai/math/blob/main/lean/docs/107.md) — OpenAI. `Artifact`. Upstream guide to the scope of the related Lean development.
- [Matrix multiplication over all fields](https://github.com/selanavot/matrix-multiplication-all-fields) — Community repository. `Artifact`. Extends the complex-field upper-bound formalization to arbitrary fields; includes upstream provenance and verification notes. This concerns the upper bound.

## The Riemann Hypothesis

- [The extended Riemann hypothesis for Dedekind zeta functions](https://github.com/openai/math/tree/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026) — OpenAI, December 11, 2026 edition. `Preprint`. States that zeros of Dedekind zeta functions in $0 < \operatorname{Re}(s) < 1$ lie on $\operatorname{Re}(s) = 1/2$ for every number field. The rational-number field gives the classical Riemann Hypothesis.
- [Family 384 in the manuscript map](https://github.com/openai/math/blob/main/CONTENTS.md#family-384) — OpenAI. `Index`. Entry point for the manuscript and associated materials.

For preparation, follow the arithmetic branch above. The scope here is Dedekind zeta functions; do not infer a statement about every class of $L$-functions from this title. This list has not independently checked the proof or replayed its formal artifacts.

## Further applications

Selected companion manuscripts show the reach of the program. All entries in this section are OpenAI `Preprint` resources; their descriptions identify the subject of the claimed result.

- [An exponential bound for sunflowers](https://github.com/openai/math/tree/main/preprints/An-exponential-bound-for-sunflowers-November-24-2026) — November 24, 2026. Combinatorial application of the Euclidean framework to sunflower-free set families.
- [The abc conjecture](https://github.com/openai/math/tree/main/preprints/The-abc-conjecture-December-11-2026) — December 11, 2026. Diophantine application concerning integer triples.
- [Schanuel’s conjecture](https://github.com/openai/math/tree/main/preprints/Schanuels-conjecture-December-11-2026) — December 11, 2026. Transcendence application concerning numbers and their exponentials.
- [Beal’s conjecture and primes of order three](https://github.com/openai/math/tree/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026) — December 14, 2026. Application of the later arithmetic development to sums of perfect powers.

## Expositions and lectures

- [Diary 0: Back from the Simons Institute](https://www.cs.columbia.edu/~baitian/writing/asymptotic-spectrum/2026-12-13-diary-00.html) — Baitian Li, December 13, 2026. `Exposition`. Researcher’s introduction to the Euclidean geometry program and its relationship to tensor spectra.
- [Diary 1: The asymptotic spectrum of tensors](https://www.cs.columbia.edu/~baitian/writing/asymptotic-spectrum/2026-12-16-diary-01.html) — Baitian Li, December 16, 2026. `Exposition`. Builds the spectral language starting from matrix rank.
- [Arithmetic Tensor Geometry and the Cost of Sharing Information](https://arxiv.org/abs/2612.21913) — Pengbin Feng, December 2026. `Preprint`. An information-sharing perspective on arithmetic tensor geometry, with additional proposed applications.
- [The asymptotic spectrum of tensors](https://www.youtube.com/watch?v=aDIiC4j4tEM) — Jeroen Zuiddam, Institute for Advanced Study, 2018. `Exposition`, video. Short introduction predating the OpenAI releases.
- [Universal points in the asymptotic spectrum of tensors](https://www.youtube.com/watch?v=8gQGtXdElMk) — Matthias Christandl, Institut Henri Poincaré, 2017. `Exposition`, video. Lecture on spectral points and quantum functionals.

## Proof artifacts and research indexes

- [OpenAI Math](https://github.com/openai/math) — `Index`. Primary distribution of the manuscripts and supporting artifacts, with an explanation of how the collection was produced.
- [Manuscript map](https://github.com/openai/math/blob/main/CONTENTS.md) — `Index`. Find individual papers and related families; start with families 379, 382, 383, 384, and 385 for this list’s main themes.
- [Release history](https://github.com/openai/math/blob/main/history.md) — `Index`. Track new releases, revisions, and withdrawals.
- [Lean library](https://github.com/openai/math/tree/main/lean) — `Artifact`. Upstream formalization sources and instructions. Check each paper’s stated coverage, theorem assumptions, and build configuration; the presence of Lean files alone does not establish that every claim in a manuscript is formalized.
- [Community revised paper index](https://mathcommunity.github.io/oai-math-revised/papers/Arithmetic-tensor-geometry-December-11-2026/) — `Index`. Alternative navigation and presentation of the arithmetic tensor geometry manuscript; consult the primary release for provenance.

Links to upstream `main` branches follow ongoing updates. For scholarly citations, use the paper’s supplied BibTeX and record the edition or an immutable commit URL.

## Contributing

Resource suggestions, corrections, accessible explanations, and documented updates are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and selection criteria. Prefer primary sources, concise annotations, and precise descriptions of verification scope.

## License

This list’s original text is available under the [MIT License](LICENSE). Linked papers, books, videos, and software retain their own licenses and copyrights.
