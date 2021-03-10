# Table of contents
1. [Introduction](#introduction)
2. [Bioinformatic Scripts](#BioinformaticScripts)
    1. [countCharAlign.py](#countCharAlign.py)
    2. [getPositionsChar.py](#getPositionsChar.py)
    3. [convert_Single_Line.sh](#convert_Single_Line.sh)
3. [Microfluidics](#microfluidics)
    1. [micGrowthSim.py](#micGrowthSim.py)
    2. [detectAndCropCircle.py](#detectAndCropCircle.py)

## Introduction <a name="introduction"></a>
Intro text

## Bioinformatic Scripts <a name="BioinformaticScripts"></a>

### countCharAlign.py <a name="countCharAlign.py"></a>
Introduction: Counts a given special character (-c argument) per position in a single line fasta formatted alignment file.

Link: [Here](https://github.com/ericHester/Main/blob/main/bioinformatic_scripts/countCharAlign.py)

Usage: `python countCharAlign.py -i inputFasta -o output -c '.'`

### getPositionsChar.py <a name="getPositionsChar.py"></a>
Introduction: Finds the flanking position where the given special character stops (and sequence begins) end ends (and sequence stops). Outputs a tab delimited file with the sequence header, start position of sequence, end position of sequence.

Link: [Here](https://github.com/ericHester/Main/blob/main/bioinformatic_scripts/getPositionsChar.py)

Usage: `python getPositionChar.py -i inputFasta -o output -c '.'`


### convert_Single_Line.sh <a name="convert_Single_Line.sh"></a>
Introduction: Converts from a multi-lined fasta format to a single-lined fasta format.

Link: [Here](https://github.com/ericHester/Main/blob/main/bioinformatic_scripts/convert_single_line.sh)



## Microfludics <a name="microfluidics"></a>

### micGrowthSim.py <a name="micGrowthSim.py"></a>
Introduction: A simulation for to find out probabilities that we will detect microbial species based on their relative abundance in the sample of origin.

Link: [Here](https://github.com/ericHester/Main/blob/main/microfluidics/sims/micGrowthSim.py)

Usage: `python micGrowthSim.py`

### detectAndCropCircle.py <a name="detectAndCropCircle.py"></a>
Introduction: A program that detects circles in an image, crops the sub-image, and writes it to file. 

Link: [Here](https://github.com/ericHester/Main/blob/main/microfluidics/code/detectAndCropCircle.py)

Usage: `python detectAndCropCircle.py -i inputImageDirectory -o outputDirectory`
