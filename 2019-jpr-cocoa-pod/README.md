# Tackling the Peak Overlap Issue in NMR Metabolomics Studies: 1D Projected Correlation Traces from Statistical Correlation Analysis on Nontilted 2D 1H NMR J-Resolved Spectra

**Authors:** **Andrés Charris-Molina**†, Gabriel Riquelme†, Paula Burdisso, Pablo A. Hoijemberg  
† equal contribution  
**Journal:** *Journal of Proteome Research*, 2019, 18, 2241–2253  
**DOI:** [10.1021/acs.jproteome.9b00093](https://doi.org/10.1021/acs.jproteome.9b00093)  
**My role:** Co-first author

## Summary

Metabolite identification in 1D ¹H NMR metabolomics is hampered by overlapping resonances, which also limits statistical total correlation spectroscopy (STOCSY). Earlier workarounds applied STOCSY to projections of tilted, symmetrized J-resolved (JRES) spectra, but they struggle when signals are very close and make database searches awkward for higher-order coupling.

This paper introduces **COCOA-POD** (COrrelation COmparison Analysis for Peak Overlap Detection), which runs STOCSY on *nontilted* JRES spectra. Correlated peaks are projected back to their true f2 positions, producing cleaner 1D correlation traces that work better as database queries, and the 45° correlation trace yields a multiplet profile free from uncorrelated neighbours.

## Key findings

- STOCSY on nontilted 2D JRES spectra to detect peaks that overlap in 1D
- Projected 1D traces place peaks at their f2 resonances → better database queries
- 45° correlation trace recovers clean multiplet profiles
- Resolution gained in 2D is preserved after projection

**Keywords:** NMR, STOCSY, J-resolved, metabolomics, metabolite identification, peak overlap

## Full text

- 🔗 [Publisher version](https://doi.org/10.1021/acs.jproteome.9b00093)
- 📬 Author copy available on request.

## Code

- COCOA-POD (MATLAB GUI → Python/PyQt6 port) — <!-- TODO: add repository link -->

## How to cite

```bibtex
@article{charrismolina2019,
  title   = {Tackling the Peak Overlap Issue in NMR Metabolomics Studies: 1D Projected Correlation Traces from Statistical Correlation Analysis on Nontilted 2D 1H NMR J-Resolved Spectra},
  author  = {Charris-Molina, Andr{\'e}s and Riquelme, Gabriel and Burdisso, Paula and Hoijemberg, Pablo A.},
  journal = {Journal of Proteome Research},
  year    = {2019},
  volume  = {18},
  pages   = {2241--2253},
  doi     = {10.1021/acs.jproteome.9b00093}
}
```
