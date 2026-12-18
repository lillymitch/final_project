# Final Project: Classifying Daguerreotypes
**Lilly and Jayda**

### Preface: Jupyter Notebooks
The number of the notebook correlates with the order in which it was created (aka the lower the number the earlier it was created and vice versa)

## 1. Introduction

Daguerreotypes, ambrotypes, and tintypes are early photographic processes that can be difficult to distinguish, especially in digital images. Identifying the process is important because different photographic materials require different preservation and handling methods.

The goal of this project was to develop an image-processing algorithm that determines whether a digital photograph is a daguerreotype. We explored whether mathematical features in an image could distinguish daguerreotypes from ambrotypes and tintypes without physically examining the original photograph.

This project applies course concepts including the Fast Fourier Transform (FFT), frequency-domain analysis, and high-pass filtering. We initially explored Gabor wavelets but ultimately developed a High-Pass Radial Filter (HPRF) approach. Images used for testing were provided by Middlebury Special Collections.

## 2. Methods

### Initial Approach: Gabor Wavelets

We first tested Gabor wavelets to identify directional textures and edges in the photographs. We applied filters at multiple orientations and scales. However, the filters often detected picture frames and other image details rather than features specific to daguerreotypes. Because this approach did not reliably distinguish the photographic processes, we moved to the HPRF method.

### Final Approach: High-Pass Radial Filtering

The final algorithm was implemented in Python using NumPy, Scikit-image, SciPy, and Matplotlib.

The algorithm follows these steps:

1. Convert the input image to grayscale.
2. Divide the image into 192 × 192 pixel tiles.
3. Apply a 2D Hann window to each tile to reduce edge effects.
4. Compute the 2D FFT and shift the zero-frequency component to the center.
5. Calculate the logarithmic magnitude spectrum.
6. Group frequency information into 360 angular bins.
7. Exclude frequencies within a radius of 5 pixels and retain frequencies below a radius of 96 pixels.
8. Compare each angular bin with the average of its 16 neighboring bins. Retain bins that are at least 20% above their local average, creating a symmetric frequency mask.
9. Apply the mask and use the inverse FFT to reconstruct each tile.

For each tile, we calculate the ratio of the standard deviation of the reconstructed tile to the standard deviation of the original tile. The final directional score is the standard deviation of these ratios across all tiles:

$$
S = \mathrm{std}\left(
\frac{\sigma_{\mathrm{filtered},i}}
{\sigma_{\mathrm{original},i}}
\right)
$$

We use a threshold of **0.033** to classify images:
- Score ≥ 0.033: Daguerreotype
- Score < 0.033: Not a daguerreotype

The algorithm runs in a Jupyter notebook. Users provide an image path, and the notebook outputs the calculated score and classification.

## 3. Results

The algorithm was tested on daguerreotype, ambrotype, and tintype photographs from Middlebury Special Collections.

| Image | Score | Classification |
|---|---:|---|
| Daguerreotype 1 | 0.03686 | Daguerreotype |
| Daguerreotype 2 | 0.04356 | Daguerreotype |
| Daguerreotype 3 | 0.03829 | Daguerreotype |
| Ambrotype 1 | 0.02644 | Not a daguerreotype |
| Ambrotype 2 | 0.02073 | Not a daguerreotype |
| Ambrotype 3 | 0.02544 | Not a daguerreotype |
| Ambrotype 4 | 0.02629 | Not a daguerreotype |
| Tintype 1 | 0.02920 | Not a daguerreotype |

One additional daguerreotype entry was a duplicate of Daguerreotype 3, so the nine test entries represented eight unique photographs.

All three unique daguerreotypes scored above the 0.033 threshold, while all ambrotypes and the tintype scored below it. These initial results suggest that the HPRF method can distinguish the examples in our dataset.

The results are promising but preliminary. The dataset is small, and factors such as lighting, reflections, camera angle, image condition, and ornate frames may affect the scores. The threshold was selected based on the available test images and has not been validated on a larger independent dataset. Further testing is needed before the algorithm can be considered reliable for general use.

## References
- Library of Congress. (n.d.). *Care, handling, and storage of photographs.* https://www.loc.gov/preservation/care/photo.html
- Tang, et al. (2010). *Digital analysis and restoration of daguerreotypes.* Proceedings of SPIE, 7531. https://doi.org/10.1117/12.838692
