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

[[https://github.com/kebrles/auxin-analysis-fiji/blob/main/GitHub_wiki_images/mask_skeleton.png|width=400px]]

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

[[https://github.com/kebrles/auxin-analysis-fiji/blob/main/GitHub_wiki_images/output_files_example.png|width=280px]]


# Measurement of fluorescence signal intensity in cell nuclei (quantitative evaluation of auxin-driven gene expression by image analysis)

## Manual data preparation

Not required.

## Procedure for running the macros

For all steps of the analysis process, macros from the appropriate `/Fiji_macros/macros_VENUS/DII-V`, `/Fiji_macros/macros_VENUS/mDII-V` or `/Fiji_macros/macros_R2D2` folder are used, depending on the type of reporter used, in the order listed below. The choice of the correct set of macros is crucial because of the different number of channels used during image acquisition and also because of the different fluorescence signal intensities, which require the use of different auxiliary macros for initial image editing.

**Processing steps:**
1. `1_find_ROIs_whole_folder.ijm` - in the original images, ROIs representing regions of nuclei are automatically found for the entire folder - the macro modifies the image according to the corresponding auxiliary macro relative to the selected reporter and creates a black and white mask, which is then used to find regions of nuclei according to the specified circularity criterion; for each nuclei, ROIs can be found in multiple slices, so according to the original image, the macro automatically selects the ROI located in the slice where the signal strength for that nucleus region is highest relative to its size, and deletes the overlapping ROIs in that region from the other slices; finally, the macro automatically saves the selected regions, each only once in the image, for each frame separately in the appropriate folder with the ending "_raw_ROIs"

* In the case of R2D2, the macro works only with the channel with the higher signal strength (mDII:ntdTomato) to make ROIs easier to find.

2. `2_review_image.ijm` - opens the original image with the selected ROIs as well as the created mask for possible inspection; in this step it is advisable to manually delete unwanted ROIs that may have been created, for example, in the first or last slices

3. `3_save_reviewed_ROIs.ijm` - after checking, saves the remaining ROIs to a folder with the ending "_reviewed_ROIs"

4. `4_open_reviewed_select_ROIs.ijm` - opens the original image with the reviewed ROIs - it is possible to do a final check and delete unwanted ROIs, for example if my goal is not to measure nuclei in the whole image

5. `5_save_selected_ROIs.ijm` - saves the selected ROIs to a folder with the ending "_selected_ROIs"

6. `6_measure_all_reviewed_whole_folder.ijm` - measures the desired values for all reviewed ROIs in the images for the entire folder, or `6_measure_selected_whole_folder.ijm` - measures the desired values for all selected ROIs in the images for the entire folder; saves the measured values automatically for each image separately in the corresponding `.csv` file

* In the case of R2D2, the macro will automatically measure the values for both fluorescence channels separately using the same ROIs; finally, it will save the measured values separately in two `.csv` files distinguished by an extension in the name.


[[https://github.com/kebrles/auxin-analysis-fiji/blob/main/GitHub_wiki_images/mask_nuclei.png|width=400px]]


# Macros for additional measurement of the cell size of the respective nuclei

**Processing steps:**
1. `1_open_selected_ROIs_select_cells.ijm` - opens the original image with the light channel and the previously selected ROIs (folder with the ending "_selected_ROIs"); according to the images, the area of each ROI is manually expanded according to the visible cell boundaries (the ROIs of the cell areas remain assigned the same name to the individual ROIs of the nuclei areas)

2. `2_save_selected_ROIs_cells.ijm` - saves the new ROI areas to a folder with the ending "_selected_ROIs_cells"

3. `3_measure_selected_cells_whole folder.ijm` - automatically measures the values for the ROIs of each image in the entire folder; automatically saves the measured values for each image to the appropriate `.csv` files

# Python scripts to merge `.csv` files of individual images in a whole folder

In the command line, the Python programming language interpreter is used to run the appropriate scripts located in the `/python_csv_merge` folder to automatically merge the values written in the `.csv` files for each image in the folder. In the case of the carrier localization scripts, the plasma membrane/intracellular signal ratios are also automatically calculated for each cell. In the case of R2D2, the ratio of signal values in the fluorescent channels (mDII:ntdTomato/DII:n3xVenus) are calculated for each cell. The result is then a single summary `.csv` file containing the measured values from all the images in that folder. Scripts can either merge the measured values from all reviewed ROIs in the pictures into a common file with the extension "_ALL", or they can merge the measured values from all selected ROIs in the images into a file with the extension "_selected_ALL".

# Tips
* For the macros to work properly, it is necessary to open the images directly and the individual channels separately - in the Bio-Formats Plugins Configuration options, it is necessary to check the "Windowless" option for the given format of the opened images (in my case Zeiss CZI).
* To make the macros work properly, it is also necessary to check and possibly manually overwrite the specified directories in the macro editor, from which for example the additional macros are called using the `runMacro` function.
* A check should also be made in the case of the specified names of the individual channels (e.g. C=0, C=1) in the macros, which may differ in the case of a different number of channels used for image acquisition.

