<div align="center">

# VisCurate: Evaluating Behavioral Equivalence of Visual Skills

[**Md Farhan Ishraq**](https://farhanishraq17.github.io/)<sup>1</sup> · [**Md Farhan Ishmam**](https://farhanishmam.github.io/)<sup>1,2</sup> · [**Reaz Hassan Joarder**](https://cse.iutoic-dhaka.edu/profile/reaz-hassan)<sup>1</sup> · [**Md Hasanul Kabir**](https://cse.iutoic-dhaka.edu/profile/hasanul/education)<sup>1</sup>

<sup>1</sup>Islamic University of Technology &nbsp;&nbsp; <sup>2</sup>University of Utah

**WACV 2027**

[**Project Page**](https://farhanishraq17.github.io/Viscurate-Website/) &nbsp;|&nbsp; [**Paper**](https://arxiv.org/abs/2610.30405) &nbsp;|&nbsp; [**Poster**](docs/VisCurate-Poster.pdf) &nbsp;|&nbsp; [**Citation**](#citation)

</div>

Two visual skills can share a description and still produce different images. **VisCurate** runs them on the
same images and compares the outputs to decide whether they can be merged.

<p align="center">
  <a href="https://farhanishraq17.github.io/Viscurate-Website/static/videos/viscurate_explainer.mp4"><img src="docs/figures/viscurate_explainer.gif" width="100%" alt="Explainer: two visual skills with the same description are run on the same images, their outputs are compared across a parameter grid, and the pair is assigned a behavioral relation."></a>
</p>

## How it works

<p align="center">
  <img src="docs/figures/overview_anim.svg" width="100%" alt="Overview of the VisCurate pipeline: (a) pairwise verification executes a candidate skill pair on shared probes over a parameter grid and assigns a behavioral relation by worst-case aggregation; (b) an LLM curator proposes edits that are applied only when the verified relation supports them.">
</p>

## Why names are not enough

A Gaussian blur and a box blur look alike at small kernel sizes and drift apart at large ones.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/figures/teaser_dark.png">
    <img src="docs/figures/teaser.png" width="100%" alt="Gaussian blur and box blur on the same striped image at kernel sizes 3 and 21, with their difference maps and the worst-case difference growing to 0.376 at kernel size 21.">
  </picture>
</p>

## Results

- **0 false merges** on 13,658 skill pairs, with 51.2% of the mergeable pairs found.
- **10 of 17** published equivalence claims hold up when the code is run.
- **53.1%** of required repairs found by the best of nine LLM curators.

<table>
  <tr>
    <td width="50%"><img src="docs/figures/relation_quality.png" alt="Per-relation precision, recall and F1 of the verifier."><br><sub>Verifier quality for each relation</sub></td>
    <td width="50%"><img src="docs/figures/f1_by_rho.png" alt="Mean F1 by corruption rate for GPT-5.5, Qwen 3.5 27B, Gemma 4 12B and Qwen 3.5 4B."><br><sub>Repair F1 as more of the library is corrupted</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/figures/screening_tradeoff.png" alt="Merge recall and share of pairs discarded by neighbour count k; recall reaches 1.0 at k = 10 with 95.1% of pairs discarded."><br><sub>Screening skips 95.1% of pairs and keeps every mergeable one</sub></td>
    <td width="50%"><img src="docs/figures/ended_rate.png" alt="Share of runs each model ended with the END action."><br><sub>Share of runs each model ended by itself</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/figures/candidate_growth.png" alt="Candidate-set size and share of all pairs as the library grows; the fit is 2.38 n to the power 1.13."><br><sub>Pairs to check grow almost linearly with library size</sub></td>
  </tr>
</table>

## Poster

<p align="center">
  <a href="docs/VisCurate-Poster.pdf"><img src="docs/figures/poster.png" width="100%" alt="VisCurate conference poster: motivation, verification method, verifier results, skill repair benchmark, model comparison, and repair F1 by defect rate."></a>
</p>

## Getting started

Requires Python 3.11 or newer.

```bash
git clone https://github.com/farhanishraq17/VisCurate-Evaluating-Behavioral-Equivalence-of-Visual-Skills.git
cd VisCurate-Evaluating-Behavioral-Equivalence-of-Visual-Skills
pip install -e .              # core harness
pip install -e ".[ml]"        # + LPIPS / DINO / CLIP comparators
pip install -e ".[viz,agent]" # optional: plotting, Anthropic client
```

```bash
viscurate skills                                   # list the 100 built-in skills
viscurate build-probes -c configs/probes_smoke.yaml -o data/probe_images
viscurate freeze-oracle --probes-dir data/probe_images -o data/oracle/oracle.json
viscurate run-benchmark --no-ml --llm-model "" -o results/smoke   # G0 benchmark, ML-free verifier
```

To rerun the paper's experiments, see [docs/REPRODUCING.md](docs/REPRODUCING.md).

## Citation

If you find VisCurate useful, please cite:

```bibtex
@inproceedings{ishraq2027viscurate,
  title     = {{VisCurate}: Evaluating Behavioral Equivalence of Visual Skills},
  author    = {Ishraq, Md Farhan and Ishmam, Md Farhan and Joarder, Reaz Hassan and Kabir, Md Hasanul},
  booktitle = {Proceedings of the IEEE/CVF Winter Conference on Applications of Computer Vision (WACV)},
  year      = {2027}
}
```

## Acknowledgements

We thank Didhiti Nahid for her helpful feedback on an earlier draft of this paper. Md. Farhan Ishraq,
in particular, wants to thank his parents, Md. Shah Alam and Afia Khatun Mily, for everything.

## License

The code is released under the MIT License. Probe images keep their own licenses: CC0 for the
synthetic probes, and CC BY 2.0 or "no known copyright restrictions" for the COCO test2017 photographs,
with per-image attribution recorded in the probe manifest.
