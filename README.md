# CSCE4110_Project
# Searching and Sorting Comparison Program

## Team Members
Braydan Gullian
Gnaneswar Allu

## Project Overview
This python Application demonstrates and compares the performance of different searching and sorting algorithms using manually entered or automatically generated datasets. The program measures execution time, comparisons, swaps, shifts, writes, and partitions where applicable. It also validates algorithm outputs for correctness.

## Implemented Algorithms

### Searching
Linear Search
Binary Search

### Sorting

Bubble Sort
Selection Sort
Insertion sort
Merge Sort
Quick Sort

## Requirements
Python 3
Numpy

# How to Setup using Ubuntu/WSL
(clone the repository using git clone https://github.com/g-allu/CSCE4110_Project.git)

1. Install Python Tools
sudo apt update
sudo apt install python3-venv python3-pip

2. Create a virtual enviroment
python3 -m venv venv

3. Activate the virtual enviroment
source venv/bin/activate

4. Install dependencies
pip install numpy

5. Run the program
python main.py


# Example Usage

Sorting: Select Sorting Algorithms, choose manual input, and enter the values 7, -2.5, 4, 1, 4. The program compares
all five sorting algorithms and displays their performance and correctness results.

Searching: Select Searching algorithms, enter a sorted dataset containing the values 1 and 7 , and select for the target 4. The program compares linear and binary search.

Generated Data: On either algorithms data entry menu select dataset generation. Enter a dataset size of 1000 to compare algorithm performance on a larger input.

Demonstration Video:

https://www.youtube.com/watch?v=bZ1DXcTMVWU
