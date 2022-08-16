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


