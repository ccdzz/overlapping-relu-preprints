# Approximation and coarse spaces in overlapping ReLU discretizations

**Haotian Yi** · Two companion preprints · December 18, 2026

Both papers study how local functions agree along shared edges. Paper I asks how the arrangement of ReLU features affects the best attainable accuracy. Paper II asks which coefficients a two-level solver should correct together.

## I. Activation Directions and Locking in Overlapping ReLU Approximations

[PDF on GitHub](./Yi_Activation_Directions_and_Locking_v2.2.pdf) · [Download from Zenodo](https://zenodo.org/records/25367821/files/Yi_Overlapping_ReLU_Approximation_v2.2(1).pdf?download=1) · Version 2.2 · [Zenodo DOI 10.5281/zenodo.25367821](https://doi.org/10.5281/zenodo.25367821)

Two grids can use the same activation directions in equal numbers and still have different approximation rates. The paper compares a split layout with a checkerboard layout and explains the difference through the traces of local functions at edges and vertices.

## II. Trace Spectra and the Cost of Prescribed Coarse Variables in Overlapping Discretizations

[PDF on GitHub](./Yi_Trace_Spectra_and_Coarse_Variables_v2.pdf) · [Download from Zenodo](https://zenodo.org/records/25367820/files/Yi_Paper_II_English_v2.pdf?download=1) · Version 2 · [Zenodo DOI 10.5281/zenodo.25367820](https://doi.org/10.5281/zenodo.25367820)

For affine functions enriched by one diagonal ReLU per cell, the paper determines the minimum coarse dimension for uniform contraction. On an 8 × 8 grid, this dimension is 77. Requiring the coarse space to contain every cell bias raises it to 140.

## Citation and license

Please cite each preprint using its version-specific DOI above. Both PDFs are unchanged from Zenodo and are distributed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).
