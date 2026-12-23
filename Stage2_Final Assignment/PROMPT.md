Create a complete, well-commented Scientific Python notebook (.ipynb) for Google Colab using NumPy, Pandas and Matplotlib.

Use the COCO 2017 validation dataset and download the following 10 manually selected images.

Image IDs: 42296, 70048, 80274, 292330, 311303, 318114, 318238, 335450, 452891, 467776.

Corresponding object annotation IDs: 587374, 1879073, 584338, 4421, 670367, 1881218, 12430, 57471, 10175, 72614.

Inspired by the CLIPAway paper (NeurIPS 2024), use Stable Diffusion 1.5 Inpainting to remove the selected objects and investigate visual hallucinations using an empty prompt.

Use the following generation settings:

* Model: stable-diffusion-v1-5/stable-diffusion-inpainting
* Empty prompt and empty negative prompt
* 30 inference steps
* Guidance scale: 7.5
* Strength: 1.0
* Seeds: 42, 43, 44 and 45
* GPU precision: torch.float16
* Five iterations of binary mask dilation using a 3×3 square kernel at the original resolution.
* Preserve the original aspect ratio using Lanczos resizing and symmetric edge padding to 512×512.
* Resize masks using nearest-neighbor interpolation and zero padding.
* Use a separate PyTorch CPU random generator for each seed.

The notebook should perform the following tasks:

1. Download and preserve the 10 original images.
2. Create a removal mask for each selected object using its COCO segmentation annotation.
3. Generate four independent modified images for each original image using the four specified seeds, producing 40 modified images in total. Preserve the original dimensions and pixels outside the editing masks.
4. Display six images side by side for each COCO image in the following order:

Original | Removal Mask | Seed 42 | Seed 43 | Seed 44 | Seed 45

5. Calculate the original object's area percentage relative to the full image using its COCO annotation.
6. Display the image ID, annotation ID, object category and original object area percentage above each comparison figure.
7. Display a Pandas summary table containing the image IDs, annotation IDs, object categories and object area percentages.
8. Document the AI model name and version, exact prompts, seeds and generation settings within the notebook for transparency and reproducibility.

Additional tasks, added in later requests:

9. For one selected output per image, segment the hallucinated object with CLIPSeg (CIDAS/clipseg-rd64-refined) using a text query and threshold per image, and report its area as a percentage of the full image.
10. Draw 10 other original images from the same dataset with a fixed random seed and save them unedited.
11. Save the images, masks, tables and run settings to a results folder and download it as a ZIP file.

Keep the code simple, clearly organized and documented in English.



