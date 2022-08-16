# Introduction

For Czech version, click [HERE](https://github.com/kebrles/auxin-analysis-fiji/wiki/Czech)!!!

## Data description

Analyzed images were stored in `.czi` format as a Z-Stack (about 7 slices). 
Two types of measurements were made:
* fluorescence signal at the plasma membrane and in the intracellular space - acquired in 1 fluorescence channel
* fluorescence signal in nuclei - acquired in 1 (DII-VENUS, mDII-VENUS) or 2 fluorescence channels (R2D2) + light channel

## Description of macros

Macros are sequentially numbered according to the order of their execution. For the macros to work properly, you need to download the auxiliary macros stored in the `/Fiji_macros/auxiliary_macros` folder.

# Measurement of fluorescence signal intensity at the plasma membrane and inside cells (quantitative evaluation of auxin carrier localization by image analysis)

## Manual data preparation

A black and white mask was manually created from the original image. The mask name must contain the name of the original image and end with the word "skeleton". All masks must be stored in a folder named "skeleton" in the appropriate directory containing the original images.

## Procedure for running the macros

For the next steps of the analysis, macros from the `/Fiji_macros/macros_skelets` folder are used in the order listed below.

**Processing steps:**
1. `2_find_ROIs.ijm` - starts searching for ROI cells according to a predefined mask for a single frame, then `2_find_ROIs_whole_folder.ijm` searches for ROIs for the entire folder of images; automatically individually arranges the searched ROIs according to the original image into the most appropriate slice where the highest signal intensity is for the plasma membrane region of the cell; finally saves the ROIs for each image separately into its own folder with the ending "_raw_ROIs"

2. `3_review_image.ijm` - opens a selected image with the appropriate ROIs; user manually checks to see if the ROIs of the cells have been assigned to different slices in the Z-Stack; user manually deletes ROIs not suitable for analysis or ROIs of unwanted cells (in my case - cells which are too small and cells of the stomatal lineage)

3. `6_save_preselected_ROIs.ijm` - automatically saves the remaining ROIs for a given image to a folder with the ending "_preselected_ROIs" and saves the deleted ROIs to a folder with the ending "_stomata_ROIs" for further processing if needed

4. `7_open_preselected_ROIs.ijm` - opens pre-selected ROIs for analysis to allow final editing of ROIs and additional deletion if necessary

5. `8_save_selected_ROIs.ijm` - saves the final ROIs for measurement to a folder with the ending "_selected_ROIs"

6. `9_measure.ijm` - measure data for the selected ROI of a single frame, or `9_measure_whole_folder.ijm` of the whole folder - the macro measures for each ROI the preset values first in a 2 pixel thick area representing the plasma membrane of the cell and then in an area representing the whole inside of the respective cell; the macro automatically saves the measured values for each frame separately in a `.csv` file

* In addition, there are macros representing optional intermediate steps in the `/Fiji_macros/macros_skelets/optional` folder.

