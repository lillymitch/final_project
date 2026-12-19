# Final Project: Classifying Daguerreotypes
**Lilly and Jayda**

## 1. Introduction

Daguerreotypes, ambrotypes, and tintypes are early photographic processes that can be difficult to distinguish, especially in digital images. Identifying the process is important because different photographic materials require different preservation and handling methods.

The goal of this project was to investigate whether image-processing features could help determine whether a digital photograph is a daguerreotype, rather than an ambrotype or tintype, without physically examining the original photograph. We explored texture and frequency-domain methods and developed a High-Pass Radial Filtering (HPRF) approach that measures directional frequency structure across local image regions.

Images used for testing were provided by Middlebury Special Collections. The method is experimental: it analyzes patterns in digital images and does not directly identify the chemical or physical materials of the original photograph.

## 2. Methods

### Initial approach: Gabor wavelets

We first explored Gabor wavelets to identify local texture and edge patterns at different orientations and scales. We created a bank of 20 Gabor kernels using four orientations (0°, 45°, 90°, and 135°) and five sigma values (1, 3, 5, 7, and 10), with frequency held constant at 0.275.

Each kernel was normalized by subtracting its mean to make it zero-mean and dividing by its L2 norm to give it unit energy. The grayscale image was normalized by subtracting its mean intensity and dividing by its standard deviation. We convolved the normalized image with the real and imaginary parts of each kernel and calculated the magnitude response using the hypotenuse of the two responses.

The filter responses were visualized to compare how different orientations and scales responded to image texture. However, Gabor responses could also emphasize picture frames, edges, and other details that were not necessarily specific to daguerreotypes. We therefore continued with a frequency-domain approach.

### Intermediate exploration: Fourier and directional-frequency analysis

We next divided grayscale photographs into 192 × 192 pixel tiles so that texture could be examined locally. When an image dimension was not an exact multiple of the tile size, an additional tile was placed at the far edge to include the remaining region; this can cause overlap with the preceding tile.

For each tile, we applied a two-dimensional Hann window to reduce edge effects and computed the 2D Fast Fourier Transform (FFT). We shifted the zero-frequency component to the center and visualized the logarithm of the Fourier magnitude. These frequency representations helped us inspect how image detail was distributed across directions.

We calculated a directional profile for each tile by grouping the Fourier magnitude into 360 one-degree angular bins, from −180° through 179°. The mean log-magnitude within each bin provided a summary of the frequency content associated with that direction. We plotted individual profiles, compared profiles from different tiles, and visualized the mean profile and standard-deviation band across all tiles. We also recorded the angles associated with each profile's maximum and minimum values.

This stage helped us explore directional structure, but the profiles alone did not provide a classification score. We developed the HPRF method to select unusually strong directions, reconstruct tiles from the selected frequency components, and measure the variation retained after filtering.

### Final Approach: High-Pass Radial Filtering (HPRF)

The final method uses the same tiled Fourier representation but adds radial frequency selection and local angular normalization. The algorithm was implemented in Python using NumPy, Matplotlib, Scikit-image, and SciPy.

The HPRF procedure is:
1. Load the photograph and convert it to grayscale.
2. Divide the image into 192 × 192 pixel tiles. Edge tiles are included when necessary and may overlap earlier tiles.
3. Apply a 2D Hann window to each tile and compute its 2D FFT.
4. Shift the Fourier transform so that the zero-frequency component is centered, then calculate the log-magnitude spectrum using log1p.
5. Calculate the angle and radial distance of each frequency coordinate. Exclude frequencies within an inner radius of 5 pixels and retain frequencies with a radius below half the tile size (96 pixels for 192 × 192 tiles).
6. Group the remaining frequency magnitudes into 360 one-degree angular bins and calculate the mean log-magnitude for each direction.
7. Normalize each angular value against the mean of its 16 neighboring bins (eight on either side, wrapping around the angular profile). The normalized value is expressed as a percentage:

$$
N_j =
\frac{
A_j - \operatorname{mean}(A_{j-8}, \ldots, A_{j+7})
}{
\operatorname{mean}(A_{j-8}, \ldots, A_{j+7})
}
\times 100
$$

where \(A_j\) is the average log-magnitude in angular bin \(j\).
8. Select directions whose normalized values are at least the threshold of 20%. These directions form a frequency-domain mask. The mask is made symmetric about the spectrum's center so that the inverse Fourier transform produces a real-valued reconstruction.
9. Multiply the shifted Fourier transform by the mask and apply the inverse FFT to reconstruct each tile using the selected directional frequency components.

### Directional score and classification

For each tile, we calculate the standard deviation of the HPRF-reconstructed tile and divide it by the standard deviation of the corresponding original tile. This ratio measures how much intensity variation remains after directional filtering, relative to the original tile. We then calculate the standard deviation of these ratios across all tiles to obtain one directional score for the image:

$$
S = \mathrm{std}\left(
\frac{\sigma_{\mathrm{filtered},i}}
{\sigma_{\mathrm{original},i}}
\right)
$$

We use a threshold of **0.033** to classify images:
- Score ≥ 0.033: Daguerreotype
- Score < 0.033: Not a daguerreotype

The second category combines ambrotypes and tintypes; the classifier does not distinguish between those two processes. The cutoff was chosen using the small set of reference images in this project and is not a validated universal boundary.

The algorithm runs in a Jupyter notebook. Users provide an image path, and the notebook outputs the calculated score and classification.

## 3. Results

The algorithm was tested on daguerreotype, ambrotype, and tintype photographs from Middlebury Special Collections.

| Image | Score | Classification |
|---|---:|---|
| Daguerreotype 1 | 0.03686 | Daguerreotype |
| Daguerreotype 2 | 0.04356 | Daguerreotype |
| Daguerreotype 3 | 0.03829 | Daguerreotype |
| Daguerreotype 4 | 0.02903 | Not a daguerreotype |
| Ambrotype 1 | 0.02644 | Not a daguerreotype |
| Ambrotype 2 | 0.02073 | Not a daguerreotype |
| Ambrotype 3 | 0.02544 | Not a daguerreotype |
| Ambrotype 4 | 0.02629 | Not a daguerreotype |
| Tintype 1 | 0.02920 | Not a daguerreotype |

Using the labels assigned to the test images, the classifier correctly identifies three of the four daguerreotypes and all five comparison images. Dag 4 is a false negative because its score falls below the 0.033 cutoff. Thus, the results are encouraging for this small sample, but they do not show perfect separation.

The notebook also compares tile-level relative standard-deviation measurements using their mean, median, standard deviation, and 90th percentile. These summaries describe how the retained variation is distributed across tiles. They should be interpreted cautiously because tiles from the same photograph are not independent examples of a photographic process.

The results are promising but preliminary. The dataset is small, and factors such as lighting, reflections, camera angle, image condition, and ornate frames may affect the scores. The threshold was selected based on the available test images and has not been validated on a larger independent dataset. Further testing is needed before the algorithm can be considered reliable for general use. 

## 3. Accessibility 
We believe that this process of identifying and digitizing photographs would be particularly beneficial towards those who are unable to travel and access daguerreotypes in other areas. Studying daguerreotypes is most often done in person, and the general population, such as independent researchers, non-college students, and people with disabilities, may not be able to reliably access museums and archives, either due to travel or costs. Because our algorithm utilizes the process of first digitizing the photographs, these could be placed into a publicly available database. Independent researchers in particular would be able to perform their own investigations without going through substantial institutional and administrative barriers.

The other community that may benefit from this would be people with visual impairment. Even for those who are not visually impaired, spotting the differences between a daguerreotype and a non-daguerreotype is already difficult. To the untrained eye, daguerreotypes and other historical photographs look similar, especially in terms of the subjects and the color. This becomes even more challenging for someone with some form of impaired eyesight. Our algorithm outputs the identification of the picture, so this would greatly reduce the need to identify based on sight. This benefit spreads out to the non-visually impaired community, as this will provide opportunities for education and make the topic much more approachable. 

There is also the non-CS community. The entire algorithm is mainly reduced to a single function where someone can upload any image and receive the classification. Of course, there is the caveat of the current function having a threshold, which determines at what relative standard deviation would an image be considered a daguerreotype. A non-CS person, or a non-math person in general, may not know how to choose an appropriate threshold. This limitation is discussed in our Future Work section. 

## 4. Ethics 
The main community that would use this the most would be photographic conservators. According to the Library of Congress, to understand the proper ways to conserve an older image, “Proper identification of the photograph’s materials (support, binder, image material, coatings, etc.) and the process of its production is essential for informing appropriate storage and handling recommendations” (Library of Congress, n.d). Daguerreotypes themselves can be easily damaged, and regular identification takes time. The handling of the daguerreotype during this process could result in accidental damage. With our algorithm, the process of identifying daguerreotypes can become efficient, and conservation efforts can be done much quicker. However, there is also the risk of overconfidence in our algorithm. The algorithm still has room for error, so having too much confidence in our algorithm could lead to a lack of oversight. Without oversight, images can be misidentified, which could lead to incorrect conservation methods, thus damaging the image. Therefore, we suggest that our algorithm be utilized along with professional judgement instead of a replacement for it. 

There is also the discussion about ownership of digital archiving. As previously mentioned, the necessity for digitization for our algorithm opens up the possibility for a public database. This in it of itself has been the center of an ethical debate over ownership. In the paper, Digital Museum Collections and Social Media: Ethical Considerations of Ownership and Use, the authors discuss how digital objects are seen as physical objects despite their format. Therefore, many museums tend to have the belief that they own the object, and therefore, “Public participation in the process of studying, displaying, documenting and digitising objects on the web is…limited” (Fouseki et. al, 2013). Museums argue that the process of collecting and categorizing objects is a specialized job, and “If anyone can access a database...then what happens to the gatekeepers? Who owns the information?” (Keene qtd Fouseki et. al, 2013). This continues to be a contentious debate, and our algorithm would inadvertently become a part of it by introducing another avenue for the general public to access photographs that would otherwise be shown in museums. 

## 5. Schedule & Issues  
Our initial schedule was based around our initial approach of using gabor wavelets, and due to that, we realized we had to switch tactics and readjust our schedule. 

Initially, our schedule was: 
**Week 1:** Review published research on what makes a daguerreotype unique/distinguishable from other types of photos. 
**Week 2-3:** Discover the proper digitization process of daguerreotypes, either finding already digitized photos or doing it ourselves. We decided to take our own photos of physical daguerreotypes from the Middlebury College Special Collections and upload them into our program. 
**Week 4-7:** Research more into gabor wavelets and utilizing it, in conjunction with second order statistics, to extract the specific texture of the daguerreotype and compare it to ambrotypes and tintypes.
Week 8: Finalize the presentation. 

The first week was accomplished smoothly, but the process of photographing daguerreotypes and ambrotypes specifically turned out to be a challenge. Both pictures were placed into ornate frames with a glass surface. When photographed, the external light reflected off of the glass surface, which heavily obscured the image. We decided to create a small, makeshift black box to photograph them, minimizing external li However, when we uploaded it to our program, the ornate frame was interfering with analyzing the image itself. So, we needed to crop out the frame as much as possible, at the expense of losing a little bit of the actual image. 

In general, weeks 1-3 were on track, but weeks 4-7 were the most difficult. Textures of daguerreotypes are quite small, and commonly, these textures are analyzed physically. However, digitizing these images makes these textures more difficult to spot, and we quickly realized that our gabor wavelet filter was not able to spot them as effectively. Therefore, we decided to switch to a different strategy, which is the one explained in our Methods section. 

Our actual schedule for Week 4 and onward became: 
**Week 4:** Do research into alternative ways of extracting information unique to daguerreotypes. Decided on utilizing the paper Digital analysis and restoration of daguerreotypes.
**Week 5-7:** Implement this paper’s algorithm and identify a statistical measure that is unique to daguerreotypes compared to other types. We decided to calculate the standard deviation across the relative standard deviation values of the image. Using this, we finished our classification algorithm 
**Week 8:** Finalize the Presentation. 

## 6. Future Work
Future work will mostly be focused on improving the accuracy of classification. We would focus on determining the optimal threshold. Despite some of the images were identified correctly, some of the daguerrotype images were misidentified due to being below the threshold. Even those that was identified correctly was only by a small margin, which is a little close for comfort. Examples of these images: 

| Image | Score | Classification |
|---|---:|---|
| Daguerreotype 4 | 0.02903| Not a Daguerreotype |
| Daguerreotype 6 | 0.02734 | Not a Daguerreotype |
| Ambro 6 | 0.03296 | Not a Daguerreotype | 

The ambrotype specifically had a score of 0.03296, which is still below the threshold, but only by 0.0004. 

We suspect that this would be done the most effectively through a machine learning algorithm. Using a larger dataset, we would train an algorithm to figure out the threshold for daguerreotypes, and apply it onto the classification function. With regards to using a larger dataset, we were only able to find one tintype image, so our dataset would be much larger and have much more variety. This dataset would also include images that may have the reflection that we encountered when digitizing them, which would allow us to test the robustness of our algorithm. Further work would also include being able to distinguish modern images from daguerreotypes, and potentially being able to identify the non-daguerreotype images as well. 

## References
- Care, handling and storage of photographs - Collections care (Preservation, Library of Congress). (n.d.). https://www.loc.gov/preservation/care/photo.html
  
- ChatGPT. (n.d.). ChatGPT. https://chatgpt.com/c/6b11aee0-e248-83e9-91c7-912ad09a2468
  
- Fouseki, K., & Vacharopoulou, K. (2013). Digital Museum collections and social Media: Ethical considerations of ownership and use. Journal of Conservation and Museum Studies, 11(1), 5. https://doi.org/10.5334/jcms.1021209
  
- Mack, M., & Mack, M. (2020, May 7). Daguerreotype exhibit explores nanotechnology’s role in preserving local history. News Center. https://www.rochester.edu/newscenter/daguerreotype-exhibition-explores-universitys-nanotechnology-research-and-history-surrounding-unique-photographic-process/
  
- Object Recognition. (n.d.). MathWorks. https://www.mathworks.com/solutions/image-processing-computer-vision/object-recognition.html
  
- Preservation of the Daguerreotype Collection. (n.d.). Library of Congress. https://www.loc.gov/pictures/collection/dag/preservation.html
  
- Tang, X., Ardis, P. A., Messing, R., Brown, C. M., Nelson, R. C., Ravines, P., & Wiegandt, R. (n.d.). Digital analysis and restoration of daguerreotypes.
