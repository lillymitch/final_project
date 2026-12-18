# Final Project: Classifying Daguerreotypes
**Lilly and Jayda**

### Preface: Jupyter Notebooks
The number of the notebook correlates with the order in which it was created (aka the lower the number the earlier it was created and vice versa)

## 1. Introduction

Daguerreotypes, ambrotypes, and tintypes are early photographic processes that can be difficult to distinguish, especially in digital images. Identifying the process is important because different photographic materials require different preservation and handling methods.

The goal of this project was to develop an image-processing algorithm that determines whether a digital photograph is a daguerreotype. We explored whether mathematical features in an image could distinguish daguerreotypes from ambrotypes and tintypes without physically examining the original photograph.

This project applies course concepts including the Fast Fourier Transform (FFT), frequency-domain analysis, and high-pass filtering. We initially explored Gabor wavelets but ultimately developed a High-Pass Radial Filter (HPRF) approach. Images used for testing were provided by Middlebury Special Collections. We also collaborated with ChatGPT for some of the more advanced concepts that were beyond the scope of this class. 

## 2. Methods

### Initial Approach: Gabor Wavelets

We first tested Gabor wavelets to identify directional textures and edges in the photographs. We applied filters at multiple orientations and scales. However, the filters often detected picture frames and other image details rather than features specific to daguerreotypes. Because this approach did not reliably distinguish the photographic processes, we moved to the HPRF method.

### Final Approach: High-Pass Radial Filtering

The final algorithm was implemented in Python using NumPy, Scikit-image, SciPy, and Matplotlib. 

This algorithm was inspired by the paper, “Digital Analysis and Restoration of Daguerreotypes.” The authors’ goal was to take daguerreotype images, and “distinguish daguerreotype plate and image features from deterioration, contaminant particulates, and optical imaging error" (Tang et al, n.d). The authors decided to focus on observational phenomena, with one of them being polishing scratches. Polishing scratches occurred when buffing a daguerreotype, which creates unique scratch patterns. The authors included a pseudo-algorithm whose purpose was to emphasize those scratches. Using this algorithm, we took the daguerreotypes that we had acquired and implemented it to a certain extent: 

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
